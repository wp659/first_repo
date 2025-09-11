# Coding, Cloud, and Naming Guidelines

This document captures the project's coding standards and cloud practices, modeled after [Azure's resource naming guidelines](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming) and [Databricks best practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/operational-excellence/best-practices).

## Function Naming

- All functions **must** use `snake_case`.
- Map use cases to function names. For example, use case 23 step 10 which concern is for example deduplication
 would become a function such as `usc23_step10_deduplicate` which might be troublesome, but is great for mapping code to documentation, also the aforementioned step should be covered in a unit test to avoid accidental changes to the use case agreed with the client and to safeguard against the client changing requirements
- Descriptive verbs should lead the name (e.g., `load_data`, `validate_schema`).
- Avoid abbreviations unless they are widely recognized.
- The naming convention is enforced via `flake8` and the `pep8-naming` plugin.

## Coding Guidelines

- Write small, composable functions with clear responsibilities.
- Include type hints for all public functions.
- Document complex logic with docstrings.
- Prefer pure functions that avoid side effects where practical.
- Maintain unit tests alongside code changes.
- Unit tests developement is expected to be done by developer
- Python is the main API for our team to develop in databricks
- UV dependency management tool is required for python

## Data Pipeline and Quality Guidelines

- Treat Delta Lake as the default storage format.
- Build pipelines using Databricks Asset Bundles.
- Define transformations as functions in shared libraries and import them into pipeline definitions.
- Write tests for all transformations and ensure unit or integration pipelines run before merging.
- Only open pull requests for code that has passed tests.
- Configure quarantine locations for tables to isolate suspect data.
- Implement data quality checks and safeguards (e.g., composite key validation) to prevent ingesting bad files; developers are responsible for data quality.

## Cloud Guidelines

- Follow Azure's [Well-Architected Framework](https://learn.microsoft.com/azure/well-architected/) for security, reliability, cost optimization, and operational excellence.
- Apply Databricks' [production workloads best practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/operational-excellence/best-practices).
- Use least-privilege access for all service principals and users.
- Parameterize environment-specific configuration to avoid hard-coded values.

## Good Practices

- Keep dependencies minimal and pinned in `pyproject.toml`.
