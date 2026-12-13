# OAMM_CAS_ADS_26_M4
[![Build and deploy docs](https://github.com/odiliameneses/https-github.com-dsl-unibe-ch-mcp-tutorial/actions/workflows/docs.yml/badge.svg)](https://github.com/odiliameneses/https-github.com-dsl-unibe-ch-mcp-tutorial/actions/workflows/docs.yml)

Repository for the **Module 4 assessment** of the CAS in Advanced Data Science (2026).

## Purpose
This repository demonstrates the Module 4 skills:
- creating and structuring a GitHub repository
- documenting a project with README files (following the CodeRefinery documentation guidelines)
- generating code documentation with **Sphinx** and publishing it as a website

Documentation: https://odiliameneses.github.io/OAMM_CAS_ADS_26_M4/


## Note on content (deviation from the assignment)
The assignment asks for one folder per CAS module containing my own work, plus a folder for the final project.
I have **not** published my work from earlier modules, because I haven't yet received confirmation that the data used there can be made public.

To still show every required skill, this repository documents the **MCP (Model Context Protocol) tutorial code** from the course instead.
The documentation workflow (READMEs, Sphinx, publishing) is the same one I would apply to my module work once publication is approved.

## Repository structure
| Path | Content |
|---|---|
| `mcp_tutorial/` | MCP server and two clients, with their own README |
| `docs/` | Sphinx sources for the documentation website |
| `.github/workflows/` | Automatic build and deployment of the docs |

## Quick start
See [mcp_tutorial/README.md](mcp_tutorial/README.md).

## Credits

The code in `mcp_tutorial/` comes from the MCP tutorial by the Data Science Lab, University of Bern:
https://github.com/dsl-unibe-ch/mcp-tutorial
It was used as course material. My own contribution is the repository structure, the READMEs and the Sphinx documentation.

## My additions to the tutorial code
- `csv_eda` tools in `mcp_tutorial/mcp_server.py`
  (`csv_eda` returns a quick exploratory data analysis of a CSV file)

## Use of AI tools
I used Claude (Anthropic) as an assistant while setting up this
repository.  I carried out all steps myself and reviewed and edited
all content.

## Author
Odilia Meneses, CAS ADS 2026
