As application complexity increases managing and reacting to application state
changes becomes a critical aspect of writing modular, maintainable code.

To address state management in an effective and unified way, TIBET includes a
collection of types focused on application state definition and processing:
`TP.core.StateMachine`, `TP.core.StateResponder`, and `TP.sig.StateSignal` (and
its subtypes).

TIBET's state machine infrastructure is tightly integrated with <a
target="_blank" href="TIBET-Signaling">TIBET Signaling</a>, making it easy to
manage state transitions using a common approach.

### [See It In Action](https://www.youtube.com/channel/UC2GrMtU0Mt9z4zxkbKVbF6A)

<a name="wins" href="#"></a>
## wins

- Built-in state machine implementation with nested state machine support.
- Integrated with TIBET signaling system, simplifying conceptual overhead.
- States can receive input data signals to allow inter-state processing.
- Handler-driven transition guards and transition execution functions.
- Easily integrated with URI Router to manage routes and states consistently.

---

<a name="toc" href="#"></a>
## Contents

#### [tl;dr](#tl)

#### [State Management Cookbook](#cookbook)

---

<a name="tl" href="#"></a>
## tl;dr

TIBET lets you define `TP.core.StateMachine` instances and define their states,
their transitions, and their guard functions. As a state machine receives input
it signals various events such as `StateEnter` and `StateExit`. The
`TP.core.StateResponder` type is particularly well suited to processing these
events.

The `TP.core.Controller` type, the supertype of `TP.core.Application`, also has
basic state machine functionality which allows controllers and the application
instance to function effectively with state machines.

See `TP.core.StateMachine`, `TP.core.StateResponder`, and their subtypes and
test suites for detailed source code examples of how to leverage state machines
in TIBET.

---

<a name="cookbook" href="#"></a>
## State Management Cookbook

Coming soon...
