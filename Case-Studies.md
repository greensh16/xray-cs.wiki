# Case Studies

Real-world examples of xray catching performance regressions and correctness
issues in HPC scientific Python workflows.

| Case Study | Cluster | Rules | Impact |
|------------|---------|-------|--------|
| [Out-of-Memory Kills on NCI Gadi](Case-Study-Gadi-Chunking) | NCI Gadi | XR001, DK001 | 6× memory reduction, job failures eliminated |
| [Zarr Metadata Bottleneck on Setonix](Case-Study-Setonix-Zarr) | Pawsey Setonix | IO003, XR007 | 350× faster store opens, 7× memory reduction |

---

If xray caught an issue in your HPC workflow, please share it! Open an issue
or pull request on GitHub with a description of the pattern, the fix, and the
measured improvement. Anonymised case studies are welcome.
