# Modiq

A suite of Revit plugins for modeling, coordination and documentation, written in C# and WPF on the Revit API.

Each tool grew out of a task I had to solve on real projects. They all follow the same idea: **the plugin proposes, a
person confirms.**

> **Status:** in active development. This repository is a showcase; the source code is private. I am happy to give a demo
> or walk through the code in an interview.

## Wall Framing

Generates studs, tracks, headers, connections and blocking from the rules of each wall type, with live elevation, section
and plan. It framed 895 walls in about 5 minutes.

![Wall Framing editor with live elevation, section and plan](img/wallframing.webp)

## SmartPDF

Brings vector PDF drawings into Revit at the right scale and position. I am now developing it to model concrete buildings
from their drawings. Rules do the preliminary work, and AI handles only what is ambiguous.

```mermaid
flowchart LR
  A[Read<br>lines and text] --> B[Sort<br>saved rules] --> C[Relate<br>marks, grids, levels]
  C -->|clear| E[Confirm<br>a person reviews]
  C -->|ambiguous| D[Ask the AI<br>MCP server] --> E
  E --> F[Create in Revit]
```

## Site Tools

Terrain between Civil 3D and Revit: pads, paths, excavations, and cut and fill volumes.

![Site Tools window with profile, section and volumes](img/sitetools.webp)

## Joins

Checks and fixes in batch which element cuts which, using an editable priority matrix.

![Join priority matrix between categories](img/joins.webp)

## Openings

Reads door and window schedules from a PDF or Excel file and builds the families from scratch.

![Window layout editor](img/openings.webp)

## More tools

| Tool | What it does |
|---|---|
| Smart Documentation | Tags, dimensions, views and sheets from saved configurations |
| Smart Types | Names, finds and creates types under one naming standard |
| Clash Openings | Detects clashes, linked models included, and cuts the openings |
| Beam Rebar | Beam reinforcement to ACI 318-19 on a scaled canvas |
| BIM Organizer | Classifies and renames views, sheets and schedules |

## How it is built

- **One codebase, several Revit versions.** The same source targets .NET Framework 4.8 and .NET 8.
- **Safe changes.** Work is grouped so that one failed element does not undo the rest.
- **Automated tests.** Calculations and windows are checked outside Revit.
- **AI through MCP.** A custom server lets an AI assistant read the model and propose changes; it cannot apply them.

## Contact

Roner Rocha Moreno · [Portfolio](https://ron673.github.io/portafolio/) ·
[LinkedIn](https://www.linkedin.com/in/roner-rocha-moreno/)

© Roner Rocha Moreno. All rights reserved. Revit and Civil 3D are trademarks of Autodesk, Inc. Modiq is not affiliated
with Autodesk.
