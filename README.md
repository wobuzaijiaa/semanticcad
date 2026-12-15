# Semantic CAD

Semantic CAD is a lightweight, low-code CAD-based engineering information modeling plugin for [MLightCAD](https://github.com/mlightcad/mlightcad).

It transforms existing CAD drawings into structured, geometry-linked information models by connecting physical locations, functional systems, equipment, relationships, movements and configurable engineering Properties within one project.

Its applications include facility and asset information management, functional system modeling, layout and infrastructure assessment, material flow engineering, concept engineering and requirements clarification.

## 1. Motivation

CAD drawings provide geometric information, while functional meaning, equipment specifications, operating requirements and engineering knowledge are frequently distributed across spreadsheets, documents and separate information systems.

The practical challenge is not simply creating drawings, but acquiring, organizing, reconciling, maintaining and communicating the information associated with them.

Semantic CAD brings this information together over existing CAD drawings, aiming to reduce duplicate entry, unnecessary remodeling and information fragmentation without requiring a comprehensive BIM model or enterprise information management platform.

The objective is a reliable, reusable information basis for engineering, facility management, project development and decision-making.

## 2. Concept

~~~text
Existing CAD drawings and engineering information
  → Physical and functional information modeling
  → Geometry, relationships and Properties
  → Progressive information enrichment and review
  → Visualization, engineering assessment and reporting
  → Information reuse, handover and continued development
~~~

**As much detail as necessary, as little as possible.**

Physical geometry, functional meaning and engineering Properties can be developed independently and reconciled progressively. Geometry-free objects, unknown dimensions and unresolved requirements are valid model states.

Independent Spatial and Application hierarchies, shared geometry and reusable property definitions allow information to be organized according to different engineering perspectives and application requirements.

Users can employ individual capabilities independently or combine them within a project, without reconstructing the underlying CAD drawings or modifying the software.

Semantic CAD supports engineering understanding, information management and decision-making throughout different project stages.

## 3. Functionality

~~~text
MLightCAD — native geometry, editing, coordinates and units
  ↕
Semantic CAD — project-wide semantic model
  ├─ Spatial       Where?
  ├─ Application   What / Why?
  ├─ Workflow      From where to where?
  │    ├─ Flows and Movements/Transfers
  │    └─ Flow-associated Routes and shared Sections
  └─ Properties and Templates
     ↓ Infrastructure analytics, visualization and reporting
     ↓ Local project storage
~~~

| Functionality | Description |
|---|---|
| Project | Multi-drawing management, Save/Autosave, integrity verification and recovery |
| Spatial | Physical hierarchy, polygon boundaries, area and perimeter |
| Application | Functional hierarchy, CAD annotation, clipping, classification and relationships |
| Flows | Logical material movement, reusable Movements/Transfers and optional local geometry |
| Routes | Flow-associated Routes, shared Sections, geometry Properties and derived Pathways |
| Properties / Templates | Typed engineering properties, review status, information source and reusable definitions |
| Infrastructure | Lengths, widths, turning angles, nominal storage indicators and evidence status |
| Reporting | HTML/Print PDF, engineering CSV, structured JSON and annotated PNG/hybrid SVG |

Semantic operations reuse native geometry without modifying CAD entities. Independent drawings need no common 3D model. Modeling and property configuration require no scripting.

Projects are stored in authorized local directories without a separate project backend. Original CAD bytes are retained, and changed native geometry can be saved as DXF.

Semantic CAD complements specialized tools for detailed design, route optimization, dynamic simulation, clearance verification, CAFM and formal engineering approval.

## 4. Getting started

### Requirements

- Windows with PowerShell and .NET.
- Desktop Chrome or Edge with File System Access and Web Locks.

The self-contained distribution includes the compiled application, Node.js runtime and local CAD resources. No separate installation of Git, Node.js or pnpm is required.

### Start the application

1. Extract the complete self-contained package.
2. Run:

~~~powershell
.\SemanticCAD.bat
~~~

3. Select **self-contained** in the launcher and click Start.
4. Open http://127.0.0.1:5173/ if the browser does not open automatically.
5. Open a native CAD drawing if required.
6. Access Semantic CAD through **View → Interface → Semantic CAD** or the `SEMANTICCAD` command.

Core CAD resources are served locally. Optional upstream cloud and AI services may require internet access.

### Update

Save and close projects, stop the launcher and back up complete project directories.

Extract the new self-contained package into a separate directory and launch it normally. Existing projects can be reopened through the Project panel. Validate updates using a disposable project before production work.

## 5. Engineering workflow

1. **Project:** Create or open a project, import and activate CAD drawings.
2. **Annotation:** Define Spatial and Application objects, geometry and relationships.
3. **Workflow (optional):** Define logical Flows, Movements/Transfers and physical Sections where relevant.
4. **Properties:** Assign relevant engineering properties and review information progressively.
5. **Save:** Persist applied semantics and changed native drawing resources.
6. **Export:** Generate engineering reports, registers and annotated drawings for review and handover.

Use only the functionality relevant to the application. Physical geometry, functional objects, engineering Properties and movement information can be developed progressively.

Apply or cancel edits before saving. Maintain one writer per project and back up complete project directories.

Save required work before closing or exiting. Native Exit and stopping the launcher do not save projects.

## 6. Acknowledgements

Semantic CAD is built on [MLightCAD](https://github.com/mlightcad/mlightcad).

MLightCAD and incorporated third-party components remain subject to their respective licenses.
