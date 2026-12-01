[![Link Badge](https://img.shields.io/badge/free_online_book-link-teal?style=flat)](https://florian-huber.github.io/data_science_course/)
![GitHub Workflow Status (with event)](https://img.shields.io/github/actions/workflow/status/florian-huber/data_science_course/deploy_book.yml?label=Deploy%20book)
![GitHub Workflow Status (with event)](https://img.shields.io/github/actions/workflow/status/florian-huber/data_science_course/CI_tests.yml)

<p align="center">
    <img src="https://github.com/florian-huber/data_science_course/blob/main/images/data_science_cover_illustration.png" width="600" alt="Book cover">
</p>

# Hands-on Introduction to Data Science using Python
Data Science course developed at the Düsseldorf University of Applied Sciences (HSD) and the Centre for Digitalization and Digitality (ZDD).

## Access the online version of this book:
For the rendered book use [this link](https://florian-huber.github.io/data_science_course/)!

## Citation & pdf version of this book:
A pdf version of this book can be found [on zenodo](https://zenodo.org/records/10074474)

This book and all material used to create the book are freely available and can be used according to the CC license (BY-NC-SA 4.0).
If you use (parts of) this book for your work, please cite the book as:

*Huber, F. (2026).*  
*Hands-on Introduction to Data Science with Python.*  
*v0.27, 2026, Zenodo. [https://doi.org/10.5281/zenodo.10074474](https://zenodo.org/records/20606452)*

## Create a Python environment for this course

This course uses [uv](https://docs.astral.sh/uv/) for Python environment and dependency management.

First, install uv by following the [installation instructions](https://docs.astral.sh/uv/getting-started/installation/).

Clone this repository:

```bash
git clone https://github.com/florian-huber/data_science_course.git
cd data_science_course
```

Install the course environment:

```bash
uv sync
```

This automatically creates a virtual environment using Python 3.12 and installs the Python libraries required for the course.

To start JupyterLab, run:

```bash
uv run jupyter lab
```

Alternatively, you can open the notebooks in VS Code and select the Python interpreter from the `.venv` directory.

## Build the book locally

The book is generated using Sphinx. Additional dependencies required for building the book are available through the optional `dev` extra.

Install the complete environment:

```bash
uv sync --extra dev
```

Build the HTML version of the book:

```bash
uv run --extra dev sphinx-build -E -a -b html . _build/html
```

The rendered book can then be opened locally at `_build/html/index.html`.