---
title: "Inside Web Components: Shadow Trees, Event Retargeting, and Slot Distribution Engines"
date: "2026-11-29T12:26:35.000Z"
description: "A deep technical analysis of browser engine mechanics behind Custom Elements, Shadow DOM encapsulation, event retargeting algorithms, and flat-tree slot distribution."
---

Browsers treat built-in HTML elements as native C++ objects mapped to JavaScript prototypes. When the browser HTML parser encounters a standard tag like a div, it instantiates a native C++ object directly in DOM memory space. Custom Elements disrupt this static binary lookup by forcing the browser engine to consult an internal element definition map during both HTML parsing and programmatic DOM creation.

Understanding how Web Components operate beneath the surface requires peeling back the abstraction layers of browser engines like Chromium's Blink and WebKit's WebCore. The process spans lifecycle registration, shadow root tree isolation, CSS rule matching boundaries, runtime flat-tree layout algorithms, and event dispatch retargeting pipelines.

## Custom Element Registry and Lifecycle Execution

When calling customElements.define with a tag name and a class constructor, the browser writes an entry into the document's CustomElementRegistry. This registry maintains an internal hash map binding tag string keys to element descriptors. Each descriptor contains pointers to the constructor, disabled features, and lifecycle callbacks such as connectedCallback, disconnectedCallback, and attributeChangedCallback.

If the HTML parser encounters a custom tag before script execution calls define, it creates an HTMLUnknownElement shell node. Once the script executes define, the browser triggers an upgrade phase. The engine traverses the DOM tree, replaces the prototype pointer of the uncustomized shell node with the registered JavaScript prototype, and executes the element constructor using the newly rebound reference context.

```mermaid
graph TD
    HTMLParser[HTML Parser encounters tag] --> CheckRegistry{In CustomElementRegistry?}
    CheckRegistry -- No --> InstantiateUnknown[Instantiate HTMLUnknownElement]
    CheckRegistry -- Yes --> InstantiateCustom[Allocate Native Element & Bind ES Prototype]
    InstantiateUnknown --> ScriptDefines[customElements.define called]
    ScriptDefines --> UpgradePhase[DOM Tree Walk & Prototype Swap]
    UpgradePhase --> RunConstructor[Execute ES Constructor with Rebound 'this']
    InstantiateCustom --> RunConstructor
```

Programmatic instantiation via the new keyword follows a distinct initialization path. The JavaScript runtime executes the ES class constructor, which immediately invokes super(). The base HTMLElement constructor interrogates the JavaScript new.target meta-property to look up the tag definition in the current document registry. It allocates the underlying native layout object, binds the native wrapper to the JavaScript handle, and returns the reference.

## Shadow Tree Isolation and Root Attachment

Shadow DOM decouples an element's rendering subsystem from the main document tree. Executing attachShadow on a host node creates a ShadowRoot object. Inside Blink, an Element node holds a pointer to an internal ElementShadow structure. This structure manages a vector of shadow trees, allowing browser engines to stack internal user-agent shadow roots alongside author-defined shadow roots.

```mermaid
graph TD
    HostNode[Host Element: user-card] --> LightDOM[Light DOM Child: span]
    HostNode --> ElementShadow[Native ElementShadow Pointer]
    ElementShadow --> RootNode[ShadowRoot: open/closed]
    RootNode --> InternalDOM[Shadow Tree: div.card-body]
    InternalDOM --> SlotNode[HTMLSlotElement: slot name=header]
```

The open and closed configuration modes alter external JavaScript access rather than layout node construction. Open mode assigns the instantiated ShadowRoot reference to the host element's public shadowRoot property. Closed mode returns the ShadowRoot instance from the initial attachShadow invocation but sets the host element's external shadowRoot property to null.

In both modes, the C++ rendering core maintains an identical structural reference from the host element to the ShadowRoot tree. Closed mode provides zero isolation against internal engine operations or browser extensions running with elevated privileges. It only conceals the root object handle from script execution targeting the host reference.

## Style Encapsulation and CSS Selector Matching Engines

Browser engines enforce CSS boundary isolation by altering selector matching behavior during style recalculation runs. In standard document execution, CSS selectors evaluate against a global document stylesheet collection. When a ShadowRoot is attached, the engine places the stylesheets declared inside that shadow root into an isolated scope index.

During style recalc passes, the engine processes each tree boundary as a separate style scope. Rules defined inside a shadow root evaluate strictly against nodes contained within that shadow root's layout tree. To handle host styling and slot integration, engines implement specialized pseudo-selectors that cross scope boundaries under strict parsing rules.

The host selector targets the host element carrying the shadow root from inside the shadow scope. The style resolver evaluates host by temporarily setting the host element as the candidate element while evaluating the shadow stylesheet rules. The host-context pseudo-class forces the engine to traverse up the parent tree outside the shadow root, testing ancestor nodes against the selector argument until it finds a match or hits the root node.

The slotted pseudo-element applies styles to nodes passed through slots from the light DOM. The layout engine evaluates slotted selectors against top-level light DOM child nodes assigned to the slot. It specifically prevents matching nested child elements beneath assigned nodes. CSS custom properties bypass shadow boundaries intentionally. Custom properties propagate down the node tree via standard CSS inheritance rules, which operate along parent-child layout branches regardless of shadow boundaries.

## Slot Distribution and Flat Tree Construction

The logical DOM tree visible to JavaScript reflection APIs differs fundamentally from the layout tree generated by the browser rendering engine. Layout engines separate the logical tree structure from the flat tree structure. The logical tree contains light DOM children assigned to the host element and internal shadow DOM children. The flat tree represents the rendered composition of light DOM nodes mapped into shadow DOM slots.

```mermaid
graph LR
    subgraph Logical DOM Tree
        Host[Host Node] --> LightChild[Light Child: h1 slot=title]
        Host --> ShadowRoot[Shadow Root]
        ShadowRoot --> SlotNode[Slot: name=title]
    end

    subgraph Flat Tree Engine
        LightChild -. Slot Distribution Algorithm .-> SlotNode
        SlotNode --> RenderedNode[Rendered Flat Node]
    end
```

Slot distribution runs whenever the engine detects structural mutations in slot names, slot element placement, or light DOM child node lists. Blink's slot assignment engine evaluates assignments by iterating over the host element's direct light DOM child nodes and inspecting their slot attribute values. It matches light DOM nodes to HTMLSlotElement instances in the shadow tree bearing identical name attributes. Unnamed light DOM nodes assign to the default slot that lacks a name attribute.

When a slot element resides inside a nested shadow root, the engine executes recursive slot distribution. The light DOM node maps to the first slot, which then maps to a deeper slot in the inner shadow tree. The flat tree engine walks this chain of slot assignments to produce an ordered sequence of renderable boxes. Light DOM nodes that fail to match an available slot are ignored by the flat tree builder, causing the layout engine to omit visual box generation for those unassigned nodes.

## Event Retargeting and Path Computation Mechanics

Events dispatched inside a shadow root must not expose internal component structure to parent document listeners. To guarantee encapsulation, the browser event engine executes an event retargeting algorithm during the dispatch phase.

When an event fires inside a shadow tree, the engine constructs a target propagation path from the source node up through parent containers to the window object. As the event traverses a shadow root boundary, the engine dynamically modifies the event.target property to reference the host element rather than the internal shadow node that originated the event.

```mermaid
sequenceDiagram
    participant InternalButton as Button (Shadow DOM)
    participant ShadowRoot as ShadowRoot Boundary
    participant HostElement as UserCard (Host Element)
    participant Document as Document Body

    InternalButton->>ShadowRoot: Event emitted (target: Button)
    Note over ShadowRoot: Retargeting Algorithm fires
    ShadowRoot->>HostElement: Crosses boundary (target rewritten to UserCard)
    HostElement->>Document: Event bubbles (target: UserCard)
```

The event engine checks the event's composed property to determine boundary propagation rules. Non-composed events like mouseenter, mouseleave, or select stop propagation when they reach a ShadowRoot boundary. Composed events like click or custom events initialized with composed set to true cross shadow boundaries uninterrupted.

Executing event.composedPath returns the array of nodes through which the event bubbles. If invoked inside an event listener attached within the shadow root, composedPath returns the full internal path including internal nodes. If called on the same event instance by an external listener outside the shadow root, the browser engine sanitizes the returned array, stripping away internal shadow nodes to prevent structural leakage.
