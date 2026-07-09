# DPF Inspector

<p align="center">
  <img src="logo/logo.png" alt="DPF Inspector Logo" width="260">
</p>

<h3 align="center">
Write workflows naturally. Inspect them visually. Synchronize them everywhere.
</h3>

<p align="center">

![Status](https://img.shields.io/badge/Status-Active%20Development-2ea44f)
![Language](https://img.shields.io/badge/C++-17-00599C?logo=cplusplus)
![Language](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![UI](https://img.shields.io/badge/UI-Qt-41CD52?logo=qt&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?logo=windows)
![Engine](https://img.shields.io/badge/Core-C++-00599C)
![Sync](https://img.shields.io/badge/Sync-Tri--Directional-blue)
![Graph](https://img.shields.io/badge/Graph-Pin--First%20Contextual-orange)
<img src="https://img.shields.io/badge/Ansys-DPF-FFB71B">
[![PyAnsys](https://img.shields.io/badge/PyDPF-core-ffc107.svg?logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAIAAACQkWg2AAABDklEQVQ4jWNgoDfg5mD8vE7q/3bpVyskbW0sMRUwofHD7Dh5OBkZGBgW7/3W2tZpa2tLQEOyOzeEsfumlK2tbVpaGj4N6jIs1lpsDAwMJ278sveMY2BgCA0NFRISwqkhyQ1q/Nyd3zg4OBgYGNjZ2ePi4rB5loGBhZnhxTLJ/9ulv26Q4uVk1NXV/f///////69du4Zdg78lx//t0v+3S88rFISInD59GqIH2esIJ8G9O2/XVwhjzpw5EAam1xkkBJn/bJX+v1365hxxuCAfH9+3b9/+////48cPuNehNsS7cDEzMTAwMMzb+Q2u4dOnT2vWrMHu9ZtzxP9vl/69RVpCkBlZ3N7enoDXBwEAAA+YYitOilMVAAAAAElFTkSuQmCC)](https://dpf.docs.pyansys.com/)
<img src="https://img.shields.io/badge/Source-Private-lightgrey">
</p>

<p align="center">
A workflow inspection and synchronization environment for Ansys DPF.
</p>

<p align="center">
  <a href="https://drive.google.com/file/d/1xPBEOqlfw6AbMSx8VBPkElXGNWeFSmfz/view?usp=sharing">
    <img src="gifs/gif.gif" alt="DPF Inspector Demo" width="900">
  </a>
  <br>
  <em>Click the preview above to watch the full demonstration.</em>
</p>

***

## Introduction

Engineering workflows have outgrown traditional node editors. Most visual workflow tools still rely on drag-and-drop interactions, manual wire management, and static source-code parsing. While adequate for small graphs, these approaches become increasingly difficult to maintain as engineering workflows grow to dozens or even hundreds of interconnected operators.

DPF Inspector approaches the problem differently. Instead of treating workflows as diagrams to draw or source code to parse, DPF Inspector treats the workflow itself as the primary artifact. Every representation (Python, C++, and the Pin-First Contextual visual graph) is synchronized through a single canonical representation, allowing developers to inspect, edit, and debug complex Ansys DPF pipelines without changing how they write code.

<p align="center">
  <img src="gifs/layout.gif" alt="DPF Inspector Interface" width="950">
</p>

<p align="center">
<i>The DPF Inspector interface combining synchronized Python, C++, and Pin-First Contextual graph editors.</i>
</p>

***

# Highlights

* Tri-directional synchronization between Python, C++, and the board
* Pin-First Contextual Graph interaction model
* Accessible for non-coders
* No drag-and-drop workflow construction
* No required coding style
* Handles arbitrarily structured Python and C++ DPF workflows
* Automatic workflow canonicalization
* Support for variadic pins
* Detection of internally generated DPF operators
* Automatic graph layout
* Built specifically for large engineering workflows

***

# Why DPF Inspector?

Traditional workflow editors often require developers to adapt their code to satisfy the limitations of the editor. Some depend heavily on static parsing, while others require explicitly maintained workflow objects or restrictive programming patterns.

DPF Inspector takes the opposite approach. 

Developers write ordinary Python or C++ using their preferred coding style. Functions, loops, helper classes, inline operator creation, conditionals, nested logic, and other language features remain completely unrestricted. If it is a valid DPF workflow, DPF Inspector reconstructs and synchronizes it without requiring developers to write code specifically for the tool.

### Zero-Friction Integration and Accessibility

Beyond its architecture, DPF Inspector was built for absolute convenience. This does not just mean providing a visual graph; it means providing a frictionless starting point. You do not need to launch a specialized standalone application, configure a project workspace, or migrate your code into a new environment.

The only prerequisites are:
* A valid Ansys installation
* A standard Python environment
* The PyDPF framework
* A C++ development environment (only if you wish to synchronize and export C++ workflows)

To inspect an existing workflow, simply paste the following two lines of code anywhere in your PyDPF script:

```python
import dpf_inspector
dpf_inspector.start()
```
The Inspector will launch immediately, fully synchronized with your current code state.

To build a workflow from scratch, paste those same two lines into an empty Python file and run it. The window will open with a fresh set of editors, allowing you to build your pipeline visually and save your final work as either a Python or C++ script.

Because the visual board perfectly synchronizes with the source code, the tool also bridges the gap between software engineers and simulation analysts. Non-coders can intuitively assemble, inspect, and modify complex DPF workflows entirely through the graphical interface, while the tool instantly generates valid, production-ready code in the background.

# Design Philosophy

DPF Inspector is designed to inspect workflows rather than source code.

It does not attempt to understand arbitrary source code. It understands DPF workflows. If a workflow exists, it can be reconstructed, synchronized, and visualized regardless of how the surrounding application is structured.

This philosophy keeps the tool focused on engineering workflows instead of becoming a general-purpose source code translator.

The objective is simple:

> If it is an acceptable DPF workflow, DPF Inspector should be able to inspect it.

***

# Core Architecture

## Workflow-First Architecture

The tool reconstructs the logical DPF workflow independently from how the source code is written.

Whether operators are:

* created inside functions
* nested inside loops
* conditionally instantiated
* returned from helper functions
* connected inline

the resulting workflow is reconstructed into the same canonical representation. Developers write ordinary Python or C++. No special coding style is required.

***

## Canonical Representation

Every editor synchronizes through a shared canonical representation instead of translating directly between Python, C++, and the board.

Crucially, DPF Inspector does not rely on native DPF serialization options like `get_topology()`. Native serialization methods can be unreliable and frequently break even in valid use cases.

Rather than repeatedly translating between independent representations, every editor reads from and writes to the same canonical representation, ensuring consistency while avoiding cumulative translation errors.

Unlike serialization-based synchronization approaches, this architecture avoids the overhead of continuously converting through formats such as JSON. The canonical representation is optimized for direct synchronization between views, providing significantly higher performance while maintaining a single source of truth across the entire application.

***

## Tri-Directional Synchronization

Changes may originate from:

* Python
* C++
* the board

These modifications are immediately reflected across every other representation. The canonical representation acts as the single source of truth for synchronization.

The workflow, not the source file, becomes the authoritative representation of the engineering pipeline.

<p align="center">
  <img src="gifs/3_sync.gif" alt="Tri-directional synchronization" width="900">
</p>

<p align="center">
<i>Editing in any view instantly updates the remaining synchronized representations.</i>
</p>

***

# Pin-First Contextual Graph

Traditional node editors ask the user where to place the next node. DPF Inspector instead asks what the user wants to do next.

Instead of dragging blocks across a canvas, manually routing wires, or searching through large operator libraries, workflow construction begins directly from the output pins of existing operators.

The interaction is intentionally minimal:

1. Click an output pin.
2. Choose from a list of compatible operators.
3. Continue working.

Connections are created automatically. Layout is updated automatically. The user focuses entirely on engineering decisions instead of diagram maintenance.

<p align="center">
  <img src="gifs/layout.gif" alt="Pin-First Contextual Graph" width="900">
</p>

<p align="center">
<i>Creating new workflow branches without drag-and-drop or manual wiring.</i>
</p>

***

## Type-Safe Workflow Construction

The Pin-First Contextual Graph follows a strict "Puzzle Piece" philosophy. Only compatible operators are presented for the selected output pin.

This provides:

* Context-aware operator discovery
* Automatic connection validation
* Prevention of illegal links
* Automatic wiring
* Automatic layout
  
The interface acts as an intelligent workflow construction environment rather than a generic node editor.

***

# Automatic Workflow Canonicalization

Real engineering applications rarely consist of simple linear scripts. Source code may contain:

* loops
* helper functions
* comments
* nested scopes
* inline expressions
* temporary variables
* conditional execution

Despite this complexity, DPF Inspector reconstructs the resulting engineering workflow into a simplified canonical representation. The synchronized Python, C++, and board remain clean, minimal, and easy to understand regardless of how complex the original source code may be.

<p align="center">
<i>Complex source code reconstructed into a simplified engineering workflow.</i>
</p>

***

# Engineering-Oriented Features

DPF Inspector is built specifically for large-scale engineering workflows. Current capabilities include:

* Tri-directional synchronization
* Pin-First Contextual Graph
* Automatic workflow canonicalization
* Variadic pin support
* Detection of internally generated DPF operators
* Support for Model operators
* Automatic graph layout
* Workflow flattening
* Seamless synchronization
* Workflow inspection and debugging

***

# Technology Stack

| Component          | Technology                      |
| ------------------ | ------------------------------- |
| User Interface     | Qt                              |
| Primary Languages  | C++ and Python                  |
| Core Engine        | C++                             |
| UI and Integration | Python                          |
| Synchronization    | Shared Canonical Representation |

***

# Full Demonstration

Watch the complete demonstration here:

**[DPF Inspector Full Demonstration](https://drive.google.com/file/d/1xPBEOqlfw6AbMSx8VBPkElXGNWeFSmfz/view?usp=sharing)**

***

# Current Status

DPF Inspector originated as part of a larger, ongoing private personal project. 

Currently, the core C++ backend and engine are almost fully developed. The user interface is undergoing active bug fixes and the integration of several completed features. Because of this, the demos, GIFs, and screenshots presented in this repository are from early test runs and do not represent the final, polished UI and overall performance.

The source code is intentionally not published at this time while future directions are being evaluated. This repository serves as the tool's page documenting the architecture, design philosophy, user experience, and capabilities of DPF Inspector.

# Acknowledgments and References

DPF Inspector was developed utilizing strictly public, open-source documentation and data provided by Ansys and the PyAnsys project. The core engine and synchronization models were built by referencing the official APIs, operator and workflow specifications. 

Below are the primary open-source resources used to build the tool:

### PyAnsys DPF (Python Documentation)
* [PyAnsys DPF Core Stable Documentation](https://dpf.docs.pyansys.com/version/stable/index.html)
* [PyAnsys DPF Operator Reference](https://dpf.docs.pyansys.com/version/stable/operator_reference_load.html)
* [PyAnsys DPF library](https://dpf.docs.pyansys.com/version/stable/api/ansys/dpf/core/index.html)
* [PyAnsys DPF Legacy Operator Reference (v0.8)](https://dpf.docs.pyansys.com/version/0.8/operator_reference_load_apis.html)

### Ansys DPF Developer (C++ Client Library)
* [DPF Framework Operator Specifications (2026 R1)](https://developer.ansys.com/docs/dpf-framework-2026-r1/operator-specifications/operator-specifications.md)
* [DPF C++ Client Library Annotated Reference (2024 R1)](https://developer.ansys.com/docs/dpf-cpp-client-library-2024-r1/annotated.xhtml)
* [DPF C++ Workflow Class Reference](https://developer.ansys.com/docs/dpf-cpp-client-library-2024-r1/classansys_1_1dpf_1_1workflow.xhtml)
* [DPF C++ Operator Class Reference](https://developer.ansys.com/docs/dpf-cpp-client-library-2024-r1/classansys_1_1dpf_1_1operator.xhtml)

