# Ray Xu

**Computer Science at the University of Waterloo** · Seeking Summer 2027 software engineering internships

I build data pipelines and real-time computer vision tools. At Nokia, I worked on production web apps. At TiriVelo, I built an iOS prototype that streamed live GPS updates to a web dashboard.

[Portfolio](https://rayxu.dev/) · [LinkedIn](https://www.linkedin.com/in/rayxurx/) · [Contact](https://rayxu.dev/#contact)

## Selected projects

### Scout · Internship search engine

Scout combines public job feeds, verifies application links, and tracks listing changes in SQLite. The project reports **45,000+ listings**. On a fixed 40-listing payload, tuning Brotli reduced median compression time from **22.38 ms to 0.05 ms**.

[Source](https://github.com/Rayhypertyper/Scout/tree/main/src) · [Dashboard architecture](https://github.com/Rayhypertyper/Scout/blob/main/docs/dashboard-fast-api.md) · [Benchmark](https://github.com/Rayhypertyper/Scout/blob/main/docs/benchmarks/dashboard-delivery-2026-09-01.md)

### Invisiboard · Invisible Keyboard

A webcam typing prototype that uses MediaPipe hand landmarks and PyTorch temporal models to detect presses and identify physical keys. It reached **95.6% press precision** and **95.7% recall** on the medium-speed development split.

[Watch the typing demo](https://rayxu.dev/keyboard/) · [Source and evaluation](https://github.com/Rayhypertyper/Invisiboard#current-verified-results)

### AirCAD · Spatial CAD

**Hack the North 2026 semifinalist.** I co-built a browser CAD tool that turns camera-tracked pen strokes into editable 3D solids. It snaps sketches to geometry, extrudes closed profiles, and exports models to FreeCAD.

[Watch the CAD demo](https://rayxu.dev/aircad/) · [Team write-up](https://devpost.com/software/aircad) · [Source](https://github.com/changkevin51/AirCad)

<a href="https://rayxu.dev/aircad/"><img src="https://rayxu.dev/aircad-demo-poster.jpg" width="520" alt="Watch AirCAD extrude a sketch into a dimensioned 3D solid"></a>

## More engineering work

- **[Rally](https://github.com/Rayhypertyper/Rally)** — Two-player browser tennis with an authoritative Node.js server that manages physics, scoring, and match state over WebSockets.
- **[HumanBench](https://github.com/Rayhypertyper/GPTMe)** — A simulated browser, mailbox, file manager, and calendar with deterministic server-side replay and scoring.
- **[Parrot](https://github.com/Rayhypertyper/Parrot)** — Voice-based crew dispatch that tracks requests and offers in PostgreSQL and keeps phones and a shared board in sync.

<!-- Recommended GitHub pin order: Scout, Invisiboard, changkevin51/AirCad, Rally, GPTMe (HumanBench), Parrot. -->
