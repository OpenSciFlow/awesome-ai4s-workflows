# Reproducibility and Provenance

This category tracks tools and design patterns for reproducible scientific computation.

OpenSciFlow should record every run as a reproducibility object: inputs, hashes, commands, tool versions, environment, container/model identifiers, outputs, citations, and limitations.

| Project | Type | Relation to OpenSciFlow | Contact priority |
|---|---|---|---|
| AiiDA | Workflow and provenance platform | Key provenance design reference | High |
| DataLad | Data management and provenance | Artifact/data provenance inspiration | Medium |
| ReproZip | Computational experiment capture | Run capture reference | Medium |
| Jacobian | Mathematical computation tool | Exact, inspectable computations for reproducible scientific experiments; not a workflow engine | Low |
| BioContainers | Container ecosystem | Container reproducibility reference | High |
| Apptainer | HPC container runtime | HPC reproducible execution target | High |

## Open questions

- What is the minimal reproducibility record for an AI for Science workflow?
- How should OpenSciFlow represent incomplete provenance?
- How should generated reports expose limitations and uncertainty?
