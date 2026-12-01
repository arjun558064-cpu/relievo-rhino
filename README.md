# Relievo for Rhino

**An AI agent that works inside Rhino 8 and Grasshopper.** It models, builds and runs Grasshopper definitions, and lets
you grow your own tools just by asking: describe the tool, correct it from a screenshot, save it, run it forever.

Rhino 8 + Grasshopper &nbsp;|&nbsp; latest release **1.9.18** &nbsp;|&nbsp;
[download](https://relievo-site.relievo.workers.dev/) &nbsp;|&nbsp; closed source

<!-- HERO GIF: user circles a wrong dimension in red → agent updates its auto-dimension tool → reruns, 15 s -->

---

## A real job, start to finish

From the field data — a user building a fabrication auto-dimension tool over several sessions:

| Step | What the user asked | What the agent did |
|---|---|---|
| 1 | "make all the dimensions necessary for fabrication" | linear, aligned and angular dimensions on the selected outline (`dim_linear`, `dim_angular`) |
| 2 | "save it as a tool on the Annotation tab" | saved the script to the library with a button (`library_save_script`) |
| 3 | "no overlapping dimensions, ever" | changed the tool's placement rule and re-ran it (`library_run`, `capture_viewport`) |
| 4 | "it only works on polylines — make it work on lines and curves" | widened the tool's input |
| 5 | "find the hole names and put leaders on a TAG sub-layer" | added tags with 15 mm landings on their own layer (`leader_add`, `create_layer`) |

10 outside users in two months; 6,400+ scripts run through it in the field.

## What's inside (223 tools on the live server; areas below counted from 193 tool declarations)

| Area | Tools | Examples |
|---|---:|---|
| Grasshopper | 49 | add components, sliders and scripts, connect wires, run and bake definitions, clusters, snapshots, optimise sliders, explain a definition |
| Curves, surfaces, solids | 24 | intersect, split, trim, rebuild, network and patch surfaces, fillet edges, shell, cap |
| Create | 21 | points to cones, extrude, revolve, loft, sweep, pipe, booleans |
| Edit and organise | 18 | move, copy, rotate, mirror, array, blocks, groups, properties |
| Agent, safety and memory | 18 | checkpoints and rollback, undo, lessons, journal, saved-tool library, user picks |
| Document and query | 15 | find, select, measure, import, export |
| Mesh and SubD | 13 | mesh from Brep, booleans, reduce, repair, SubD to Brep |
| Views and layers | 12 | named views, construction planes, clipping planes, captures |
| Scripting | 7 | C#, Python, RhinoScriptSyntax search, API search, any Rhino command |
| Annotation | 7 | linear, radial and angular dimensions, leaders, hatches, text dots |
| Analysis | 5 | curvature, draft angle, clash check, deviation |
| Materials | 4 | PBR materials and presets |

<details>
<summary><b>Built to be trusted on a live model</b></summary>

- **One undo per change**, and named checkpoints you can roll back to.
- **Many objects, one call.** Twelve columns or ten walls are one batch: one answer, one picture, one Ctrl+Z.
- **It works in the file you have open** — never starts another Rhino or opens another document unless asked.
- **It remembers its mistakes** and reads the lesson before similar work.
- **A no-clash gate.** A geometry call that would create a clash is held: reported, or rolled back with the person asked.
- **A receipt for every call.** Rhino's own document events say exactly what each call changed and where it now stands.
</details>

<details>
<summary><b>Releases</b></summary>

27 public releases from 1.6.0 to 1.9.18 (Oct 2026). Latest:

| Version | Date | What changed |
|---|---|---|
| 1.9.18 | 2026-10-13 | C# scripts work with every Grasshopper plug-in; Preview is back and more reliable; fewer errors, tested on real projects |
</details>

## Part of Relievo

Relievo also runs inside [Revit](https://github.com/arjun558064-cpu/relievo-revit),
[AutoCAD](https://github.com/arjun558064-cpu/relievo-autocad) and [Tekla](https://github.com/arjun558064-cpu/relievo-tekla),
on one shared platform, and can be followed from a phone with [Relievo Remote](https://github.com/arjun558064-cpu/relievo-remote-app).

---

© 2026 T.D. Arjun. All rights reserved. This repository holds documentation only; the source is private.
Built by [T.D. Arjun](https://github.com/arjun558064-cpu).
