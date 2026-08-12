Source: [refactoring.guru/design-patterns/catalog](https://refactoring.guru/design-patterns/catalog)

The 22 patterns in this catalog (a subset of the classic Gang-of-Four patterns) are grouped into three families:

- **Creational** — how objects get created
- **Structural** — how objects/classes are composed into larger structures
- **Behavioral** — how objects communicate and share responsibility

### Creational Patterns

Flexible, decoupled ways to create objects instead of `new`-ing concrete classes everywhere.

**Factory Method** — Defines an interface for creating an object, but lets subclasses decide which concrete class to instantiate.
- Problem solved: Avoids hard-coding concrete classes; adding new product types would otherwise mean editing existing code everywhere.
- Use when: You don't know exact object types ahead of time, you're building an extensible library/framework, or you want to reuse pooled/cached objects.

**Abstract Factory** — Produces families of related objects without specifying their concrete classes.
- Problem solved: Keeps a whole *family* of related products (e.g., matching UI widgets for different OS themes) consistent and swappable together.
- Use when: Your code must work with multiple related product families, and products from one family must always be used together.

**Builder** — Constructs complex objects step by step, separating construction from representation.
- Problem solved: The "telescoping constructor" problem — too many optional constructor parameters or subclasses for every configuration.
- Use when: An object needs many optional parts/configurations, or you want to build different representations using the same construction steps (e.g., building trees).

**Prototype** — Copies existing objects without depending on their concrete classes (via cloning).
- Problem solved: Copying objects when you don't know their concrete type or can't access private fields directly.
- Use when: You need to duplicate objects (including ones from third-party interfaces) or want pre-configured "template" instances instead of many subclasses.

**Singleton** — Ensures a class has only one instance and provides a global access point to it.
- Problem solved: Uncontrolled global state / multiple instances of a shared resource, and unsafe global variables.
- Use when: Exactly one instance must be shared (e.g., a config manager, connection pool, logger), with optional lazy initialization.

### Structural Patterns

Assemble classes/objects into larger, flexible structures without making them fragile.

**Adapter** — Converts one interface into another so otherwise-incompatible objects can work together.
- Problem solved: Integrating code/libraries whose interfaces don't match and can't be modified.
- Use when: Wiring up legacy code, third-party libraries, or reusing a class whose interface doesn't fit your codebase.

**Bridge** — Splits a class hierarchy into two independent hierarchies — abstraction and implementation — connected at runtime.
- Problem solved: Combinatorial explosion of subclasses when a class varies along two or more independent dimensions (e.g., shape × color).
- Use when: You need to extend a class along multiple independent dimensions or swap implementations at runtime.

**Composite** — Composes objects into tree structures and lets clients treat individual objects and compositions uniformly.
- Problem solved: Awkward, type-checking-heavy code needed to work with nested/hierarchical structures.
- Use when: You have (or need) a tree-like structure — file systems, UI components, org charts — and want uniform handling of leaves and containers.

**Decorator** — Attaches new behavior to an object dynamically by wrapping it in "decorator" objects.
- Problem solved: Combinatorial subclass explosion when trying to add optional behaviors via inheritance.
- Use when: You need to add/remove responsibilities at runtime, or inheritance is impractical (e.g., final classes).

**Facade** — Provides a simplified, unified interface to a complex subsystem.
- Problem solved: Tight coupling to complex subsystem internals, making code hard to use and maintain.
- Use when: You want a simple entry point into a complex library/framework, or want to isolate client code from subsystem changes.

**Flyweight** — Shares common (intrinsic) state across many objects to reduce memory usage.
- Problem solved: Excessive RAM usage from creating huge numbers of similar objects.
- Use when: You need to support a very large number of similar objects and memory is a bottleneck (e.g., particles, glyphs, map tiles).

**Proxy** — Provides a substitute/placeholder object that controls access to a real object.
- Problem solved: Need to add behavior (lazy loading, caching, access control, logging) around an object without changing it.
- Use when: Delaying creation of a heavy object, controlling access, caching results, or proxying a remote service.

### Behavioral Patterns

Manage algorithms and the assignment of responsibilities/communication between objects.

**Chain of Responsibility** — Passes a request along a chain of handlers; each decides to process it or pass it on.
- Problem solved: Bloated, tightly-coupled request-handling code with rigid processing order.
- Use when: Multiple handlers might process a request, the set/order of handlers may change at runtime, or you want to avoid duplicated validation logic.

**Command** — Turns a request into a stand-alone object containing everything needed to execute it.
- Problem solved: Tight coupling between UI triggers (buttons, menus) and the business logic they invoke.
- Use when: You need undo/redo, queued/scheduled/remote execution, or want to decouple invokers from receivers.

**Iterator** — Lets you traverse a collection's elements without exposing its underlying structure.
- Problem solved: Different collection internals (list, tree, graph) make uniform traversal hard; embedding traversal logic bloats the collection class.
- Use when: You want to hide a complex collection's internals, support multiple traversal algorithms, or run several iterations concurrently.

**Mediator** — Centralizes communication between objects through a mediator instead of direct references.
- Problem solved: Chaotic, tightly-coupled webs of object dependencies that are hard to reuse or modify.
- Use when: Many objects interact in complex ways and you want to centralize/simplify that communication (e.g., dialog/UI component coordination).

**Memento** — Captures and restores an object's internal state without violating encapsulation.
- Problem solved: Need for undo/rollback without exposing private internal state.
- Use when: Implementing undo/redo, snapshots, or transaction rollback.

**Observer** — Defines a subscription mechanism so multiple objects are notified of events on another object.
- Problem solved: Coordinating one-to-many state-change notifications without tight coupling or constant polling.
- Use when: Multiple objects must react to another object's state changes (event systems, GUI listeners, pub/sub).

**State** — Lets an object change its behavior when its internal state changes, as if it changed class.
- Problem solved: Massive, unwieldy conditional (if/switch) logic that grows with each new state.
- Use when: An object's behavior depends heavily on state, and state-specific logic keeps growing/duplicating.

**Strategy** — Defines a family of interchangeable algorithms encapsulated in separate classes.
- Problem solved: One class bloated with multiple algorithm variants and conditional selection logic.
- Use when: You need to swap algorithms at runtime, or want to eliminate large conditionals that pick between algorithm variants.

**Template Method** — Defines the skeleton of an algorithm in a base class, letting subclasses override specific steps.
- Problem solved: Code duplication across classes implementing near-identical algorithms.
- Use when: Several classes share the same overall algorithm structure but differ in a few steps.

**Visitor** — Separates algorithms from the objects they operate on by moving behavior into visitor classes.
- Problem solved: Adding new operations to a stable class hierarchy without modifying those classes.
- Use when: You need to perform varied, unrelated operations across an object structure (e.g., an AST) without polluting the element classes.

### Quick Reference: Which Pattern for Which Scenario

| Scenario | Pattern | Category |
|---|---|---|
| Don't know exact object type until runtime; want subclasses to choose it | **Factory Method** | Creational |
| Need to create families of related objects that must match (e.g., themed UI kits) | **Abstract Factory** | Creational |
| Object has many optional parameters / complex step-by-step construction | **Builder** | Creational |
| Need to copy/clone objects without depending on their concrete class | **Prototype** | Creational |
| Must guarantee only one instance exists (config, connection pool, logger) | **Singleton** | Creational |
| Need to plug an incompatible interface/library into your code | **Adapter** | Structural |
| Class explodes into subclasses from combining two independent dimensions (e.g. shape × platform) | **Bridge** | Structural |
| Need to model and traverse tree/hierarchical structures uniformly | **Composite** | Structural |
| Want to add/remove behavior on an object dynamically, without subclass explosion | **Decorator** | Structural |
| Complex subsystem needs a simple, single entry point | **Facade** | Structural |
| Millions of similar objects are eating too much memory | **Flyweight** | Structural |
| Need lazy-loading, access control, caching, or logging around an object | **Proxy** | Structural |
| Request may be handled by one of several handlers, order/set may vary | **Chain of Responsibility** | Behavioral |
| Need undo/redo, queued, or remote-executable operations | **Command** | Behavioral |
| Need to traverse a collection without exposing its internal structure | **Iterator** | Behavioral |
| Many objects communicate in a tangled, tightly-coupled way | **Mediator** | Behavioral |
| Need to snapshot/restore object state (undo, rollback) without breaking encapsulation | **Memento** | Behavioral |
| One object's changes must notify many dependents (events, pub/sub) | **Observer** | Behavioral |
| Object behavior should change based on internal state, avoiding giant if/switch blocks | **State** | Behavioral |
| Need interchangeable algorithms selectable at runtime | **Strategy** | Behavioral |
| Multiple classes share the same algorithm skeleton but differ in a few steps | **Template Method** | Behavioral |
| Need to add new operations across a stable object hierarchy without modifying it | **Visitor** | Behavioral |

### Category Cheat Sheet

| Category | Core Question | Patterns |
|---|---|---|
| **Creational** | "How do I create this object flexibly?" | Factory Method, Abstract Factory, Builder, Prototype, Singleton |
| **Structural** | "How do I compose objects/classes into bigger structures?" | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy |
| **Behavioral** | "How do objects communicate and share responsibility?" | Chain of Responsibility, Command, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor |
