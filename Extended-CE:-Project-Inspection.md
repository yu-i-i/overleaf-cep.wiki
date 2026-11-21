Project Inspection provides static analysis of LaTeX projects to help users understand project structure, identify potential issues, and navigate dependencies. It runs without compiling the project or modifying source files.

## Features

- Dependency tree: Visualizes relationships between source files, figures, tables, labels, references, citations, and bibliography entries.
- Missing components: Detects missing files, figures, bibliography resources, labels, and citation keys.
- Unused components: Identifies unused or unreferenced files, figures, labels, and bibliography entries.
- Duplicates: Detects duplicate labels, bibliography keys/titles, and figure/table captions.
- Circular dependencies: Detects cycles in file inclusion relationships.
- Figure and table checks: Reports figure and table environments without labels.
- Navigation: Allows users to jump from analysis results to the corresponding files and source locations where supported.
- Multiple entry points: Supports analyzing up to 50 selected source documents.

## Usage

1. Open Project Inspection from the editor's sidebar.
2. Select one or more entry-point documents. The project's main document is selected by default when available.
3. Click Analyze to inspect the project.

The results include a project overview, dependency tree, and detected issues grouped by category.

## Limitations

- Project scope: Only resources within the Overleaf project are inspected. External LaTeX packages and resources are not analyzed.
- Static analysis: Dynamically generated paths, macros, or references may not be resolved reliably.
- Incomplete results: Parse errors, ambiguous references, or skipped files may prevent some checks from completing. Large results or dependency graphs may also be truncated.
- False-positive prevention: When a reference cannot be resolved confidently, the analyzer may suppress related warnings. Consequently, some actual issues may go undetected.

A coverage warning indicates that part of the project could not be analyzed conclusively or that results were truncated. It does not necessarily indicate an error in the LaTeX project.

## Configuration

Project Inspection is disabled by default. Enable it using:

```env
PROJECT_INSPECTION_ENABLED=true
```

The following environment variables control resource limits and worker execution:

| Variable | Default | Description |
|---|---|---|
| `PROJECT_INSPECTION_MAX_SOURCE_MB` | `25` | Maximum total size of project source documents (MB). |
| `PROJECT_INSPECTION_MAX_BIB_MB` | See below | Maximum size of an individual binary bibliography file (MB). |
| `PROJECT_INSPECTION_MAX_TOTAL_BIB_MB` | `25` | Maximum total size of loaded binary bibliography files (MB). |
| `PROJECT_INSPECTION_WORKER_CONCURRENCY` | `2` | Maximum number of concurrent analysis workers per server process. |
| `PROJECT_INSPECTION_TIMEOUT_MS` | `30000` | Maximum execution time per analysis worker (milliseconds). |