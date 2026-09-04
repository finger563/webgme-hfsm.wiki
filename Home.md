# WebGME HFSM

Draw a hierarchical state machine — the UML kind, with nesting,
history, choice pseudostates and typed event payloads — simulate it
while you are drawing, and generate readable, dependency-free C++17
from it.

### ▶ [Try it in your browser](https://finger563.github.io/webgme-hfsm/)

No install, no account, no server. Pick *Complex* from **Load
example…**, press **Generate**, and edit or simulate the diagram.
Everything happens on your own machine.

---

## What this wiki is for

The [**README**](https://github.com/finger563/webgme-hfsm#readme) is
the front door: what the tool does, how to run it, and how to install
the server. This wiki holds the longer material that does not belong
in a README.

| | |
| --- | --- |
| [**How to write HFSM Code**](https://github.com/finger563/webgme-hfsm/wiki/How-to-write-HFSM-Code) | The long one. Writing entry / exit / tick code and guards, what is in scope, and integrating the generated code into your own build. |
| [**How to integrate HFSM into your WebGME project**](https://github.com/finger563/webgme-hfsm/wiki/How-to-integrate-HFSM-into-your-WebGME-project) | Importing the meta as a library and adding the visualizer to an existing WebGME project. |
| [**Basic Development Process**](https://github.com/finger563/webgme-hfsm/wiki/Basic-Development-Process) | The modelling workflow: `isComplete`, filling in actions, iterating with the simulator. |
| [**Videos**](https://github.com/finger563/webgme-hfsm/wiki/Videos) | Walkthroughs on YouTube. |

## Where the documentation lives

Most of it is in the repository, next to the code it describes, so it
cannot drift from it:

| | |
| --- | --- |
| [README](https://github.com/finger563/webgme-hfsm#readme) | Features, the playground, the WebGME editor, the command line |
| [docs/PLAYGROUND.md](https://github.com/finger563/webgme-hfsm/blob/main/docs/PLAYGROUND.md) | The browser playground: editing, simulating, comparing versions |
| [docs/SEMANTICS.md](https://github.com/finger563/webgme-hfsm/blob/main/docs/SEMANTICS.md) | Exactly what happens when an event is handled — shared by the simulator and the generated code, including the deliberate deviations from UML |
| [docs/CLI.md](https://github.com/finger563/webgme-hfsm/blob/main/docs/CLI.md) | `hfsm-gen` and `hfsm-diff` |
| [docs/VALIDATION.md](https://github.com/finger563/webgme-hfsm/blob/main/docs/VALIDATION.md) | What is checked before anything is generated, and how CI proves it |
| [docs/DEPLOYMENT.md](https://github.com/finger563/webgme-hfsm/blob/main/docs/DEPLOYMENT.md) | Running the WebGME server, locally or hosted |

## Three ways to use it

**The playground** — [in your
browser](https://finger563.github.io/webgme-hfsm/), nothing installed.
Draw, edit, simulate, generate, and compare two versions of a machine.

**The WebGME editor** — everything the playground does, plus several
people in one model at once, project history and undo. Needs Node.js
and MongoDB, or the Docker image; see the
[README](https://github.com/finger563/webgme-hfsm#the-webgme-editor).

**The command line** — `hfsm-gen` generates and `hfsm-diff` answers
*did this change the machine?*, both without a browser. See
[docs/CLI.md](https://github.com/finger563/webgme-hfsm/blob/main/docs/CLI.md).

All three run the same generator: `src/common` and the templates are
shared, and CI fails if their output stops being byte-identical.
