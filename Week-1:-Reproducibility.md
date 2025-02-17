⏰ (expected vs actual time taken) - 1 hour : x hours     
✨ = points I found insightful / interesting     

## Reproducible, scalable, and shareable analysis pipelines with bioinformatics workflow managers
### Citation
Wratten, L., Wilm, A., & Göke, J. (2021). Reproducible, scalable, and shareable analysis pipelines with bioinformatics workflow managers. Nature methods, 18(10), 1161–1168. https://doi.org/10.1038/s41592-021-01254-9

### Notes
**1. Challenges in Computational Biology Workflows**     
**Problem of Reproducibility**     
* Software versions, parameters, and reference data versions can significantly impact results.
* Traditional pipelines built with custom scripts or Makefiles often suffer from: High dependence on local infrastructure, Poor documentation and version tracking.
* Inability to easily resume failed runs.
**Portability Issues**     
* Running the same analysis across different environments (local machine, HPC, cloud) is difficult.
* Software dependencies and OS-specific issues prevent seamless execution.
**Scalability Concerns**     
* Large datasets require efficient resource management.
* Traditional methods lack built-in parallelization and job scheduling.
