---
title: "Inside Ceph CRUSH: Scalable Object Placement Without a Metadata Bottleneck"
date: "2026-12-29T11:30:44.000Z"
description: "A deep dive into the deterministic placement algorithm that eliminates central metadata lookups in distributed storage."
---

Most distributed storage systems eventually die by the sword of their own metadata. When you scale to billions of objects across thousands of disks, the simple act of remembering where every bit of data lives becomes a massive liability. If you store that mapping in a central database, every read and write requires a trip to that database. You can try to cache it or shard it, but you are still stuck with a central point of truth that has to be kept consistent, backed up, and scaled. Ceph took a different path. It decided that the client should not look up where data is, it should calculate it. This calculation is handled by an algorithm called CRUSH, or Controlled Replication Under Scalable Hashing.

CRUSH is a deterministic function that takes an object ID and a map of the cluster as inputs and spits out the exact list of disks where that object should be stored. Because the cluster map is small, every client and every storage node can hold a copy of it. There is no central authority to ask. If you have the map and the algorithm, you have the address of every piece of data in the system. This allows Ceph to scale to petabytes without the metadata server becoming a bottleneck because the metadata server is essentially gone from the data path.

```mermaid
graph TD
    Obj[Object: 'image.png'] --> Hash[Hash Function]
    Hash --> PG[Placement Group: 4.a1]
    PG --> CRUSH[CRUSH Algorithm]
    Map[Cluster Map] --> CRUSH
    Rule[Placement Rule] --> CRUSH
    CRUSH --> OSDs[OSD List: 12, 45, 82]
```

To keep the management overhead low, Ceph does not run the CRUSH algorithm on every single object. Instead, objects are grouped into Placement Groups. An object ID is hashed to find its Placement Group, and then CRUSH maps that Placement Group to a set of OSDs, which are the physical disks. When the cluster state changes, such as a disk failing or a new rack being added, the cluster map is updated. The CRUSH algorithm then recalculates the positions. Because the algorithm is stable, a small change in the cluster map only causes a small amount of data to move. This is the same principle as consistent hashing but with a critical addition: awareness of physical topology.

Traditional consistent hashing is topology blind. It treats all nodes as equal points on a ring. In a real data center, this is a recipe for disaster. If you randomly place three replicas of a piece of data, there is a statistical chance they all end up on the same host or in the same rack. If that rack loses its power supply, you lose all your replicas. CRUSH solves this by modeling the cluster as a hierarchy of buckets. You define the structure of your data center, from rows and rooms down to individual hosts and disks. The algorithm can then be given rules like 'pick three replicas, but ensure they are all in different racks'.

```mermaid
graph TD
    DC[Root: Data Center] --> Room1[Room: North]
    DC --> Room2[Room: South]
    Room1 --> Rack1[Rack: A1]
    Room1 --> Rack2[Rack: A2]
    Rack1 --> Host1[Host: Alpha]
    Host1 --> OSD0[OSD: 0]
    Host1 --> OSD1[OSD: 1]
    Rack2 --> Host2[Host: Beta]
    Host2 --> OSD2[OSD: 2]
```

Inside the algorithm, the process of selection is a recursive descent through this tree. For a given Placement Group, CRUSH starts at the root bucket. It uses a pseudo-random function to select a child bucket, then moves down to that child and repeats the process until it hits a leaf node, which is a physical disk. The selection at each level is determined by the bucket type and the weights assigned to the items inside it. Most modern Ceph clusters use the Straw2 bucket type. Straw2 works like a high-stakes drawing where every item in the bucket is assigned a value based on a hash of the Placement Group ID and the item's own weight. The item with the highest value wins the draw. 

When a disk fails, the map is updated to reflect that its weight is now zero. During the next calculation, the Straw2 selection process will naturally ignore that disk. Because of the way the hash works, only the data that was previously stored on the failed disk needs to be moved to other disks. The rest of the data stays exactly where it is. This minimizes the massive rebalancing storms that plague other distributed filesystems. 

One of the most complex parts of CRUSH is handling collisions. If a rule says to pick three OSDs in different racks, but the algorithm happens to pick two OSDs that fall into the same rack, it has to backtrack or perform a retry. It keeps a local counter and re-runs the hash with a different seed until it finds a valid target that satisfies the constraints. This ensures that even if your hardware layout is messy or asymmetric, the data distribution remains uniform and resilient. 

CRUSH transforms a massive storage problem into a localized compute problem. It trades a tiny bit of CPU cycles on the client and the OSD for the ability to scale horizontally without ever hitting a metadata ceiling. It is the reason you can manage exabytes of data with a relatively small team, because the algorithm handles the tedious work of data placement and recovery according to the physical reality of your hardware.
