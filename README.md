# MLEvol — Continuous and Efficient Evolution of ML Systems: an Ecosystem-driven Approach

MLEvol is a research project at the Universitat Politècnica de Catalunya (UPC-BarcelonaTECH), carried out by the [GESSI](https://gessi.upc.edu) research group.

The Machine Learning (ML) ecosystem grows very fast: new datasets, pre-trained models, pipelines, platforms and tools appear every day. Machine Learning Systems (MLS) that depend on these assets must evolve at the same pace. MLEvol treats the ML ecosystem itself as a driver of system evolution. The project develops Software Engineering methods, practices and tools to support the continuous and efficient evolution of MLS and the adaptation of their MLOps life cycle.

More information about the project's objectives, team and publications is available on the [MLEvol website](https://mlevol.upc.edu/en).

This organisation hosts the source code and related artefacts of the tools developed in MLEvol: prototypes, reference implementations and scripts that support the project's experiments and case studies.

## Public repositories

### [DSDTaxonomy](https://github.com/MLEvol/DSDTaxonomy)

Website of the **Taxonomy of Dataset Differences for ML Pipeline Evolution**. The taxonomy classifies the differnces that can occur between two versions of a dataset into five dimensions and fifteen elementary change categories. The taxonomy is stored as structured data (YAML), and the site is generated from it with Zensical and deployed to GitHub Pages.

- Website: <https://mlevol.github.io/DSDTaxonomy/>
- Paper: A. Abelló, C. Gómez, L. López, C. Ayala. "A Taxonomy of Dataset Changes for Supporting Machine Learning Pipeline Evolution." PROFES 2026, LNCS vol. 17339, 2027. <https://doi.org/10.1007/978-3-032-45954-1_32>
- Language: Python

### [DSDifferences](https://github.com/MLEvol/DSDifferences)

Automated pipeline that analyses the how datasets hosted on Hugging Face change between consecutive versions. Using the public Hugging Face API, it identifies datasets with multiple versions, extracts the differences between consecutive versions and classifies the type of change. Results are loaded into a DuckDB data warehouse (built with dbt) and can be explored through a read-only Streamlit interface. The pipeline can run locally or with Docker.

- Language: Python
- Documentation: in Catalan (see `docs/README.md` in the repository)

### [GreenPrompt-Guide](https://github.com/MLEvol/GreenPrompt-Guide)

Web application and catalog of **Green Prompt Engineering** practices, that is, ways of writing prompts for language models that reduce the computational resources needed to obtain a good response. The catalog provides descriptions, examples and performance metrics for each practice, with filtering by category, model and prompting technique. Users can submit new practices for review. The project started as a bachelor's thesis at the Facultat d'Informàtica de Barcelona (FIB), UPC.

- Stack: Next.js, TypeScript, Prisma, Ollama
- License: GPL-3.0

## Funding

MLEvol is supported by grant PID2024-156019OB-I00, funded by MICIU/AEI/10.13039/501100011033.
