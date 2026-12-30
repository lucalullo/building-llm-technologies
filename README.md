# Building LLM Technologies

A collection of ten self-contained educational notebooks that make the building blocks of modern language models visible through small, inspectable numerical examples in Python.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white) [![Kaggle](https://img.shields.io/badge/Kaggle-Notebook-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/lucalullo/building-llm-technologies)

[Kaggle notebook](https://www.kaggle.com/code/lucalullo/building-llm-technologies) · [GitHub repository](https://github.com/lucalullo/building-llm-technologies) · [Technical report](project-report.pdf)

[![Project roadmap and architecture](project-infographic.png)](project-infographic.png)

## Overview

The notebooks study three groups of mechanisms: token representation and attention, the Transformer block, and decoding. Rather than train a model, they expose individual operations and their intermediate values. The examples complement the trainable architectures in Building LLM.

## Current capabilities

- Construct a causal mask and illustrate position-dependent representations.
- Compare two predefined attention distributions over token positions.
- Compute residual addition, feature-wise normalization and a simple feed-forward transformation.
- Combine fixed transformations into an illustrative post-normalization Transformer block.
- Convert logits into probabilities and compare temperature, top-k and top-p candidate filtering.

## Architecture

The workflow or conceptual map is summarized below.

```text
Token representation → visibility / positional information
    → illustrative attention patterns
    → residual + normalization → feed-forward → residual + normalization
    → logits → softmax → temperature or candidate filtering
    (conceptual map across independent notebooks, not a trained model)
```

## Version guide

Each numbered notebook is an independent technique with its own report and visual explanation.

| Version | Focus | Notebook | Report | Infographic |
| --- | --- | --- | --- | --- |
| V01 | **Causal mask** - Prevent a token from attending to positions that come after it. | [Notebook](v01-causal-mask/building-llm-technologies.ipynb) | [PDF](v01-causal-mask/version-report.pdf) | [PNG](v01-causal-mask/version-infographic.png) |
| V02 | **Positional encoding** - Add position-dependent vectors so identical content can occupy different represented positions. | [Notebook](v02-positional-encoding/building-llm-technologies.ipynb) | [PDF](v02-positional-encoding/version-report.pdf) | [PNG](v02-positional-encoding/version-infographic.png) |
| V03 | **Multi-head attention** - Pair two predefined attention distributions by token position without computing projected attention heads. | [Notebook](v03-multi-head-attention/building-llm-technologies.ipynb) | [PDF](v03-multi-head-attention/version-report.pdf) | [PNG](v03-multi-head-attention/version-infographic.png) |
| V04 | **Residual connection** - Preserve an input by adding a transformation to it instead of replacing it. | [Notebook](v04-residual-connection/building-llm-technologies.ipynb) | [PDF](v04-residual-connection/version-report.pdf) | [PNG](v04-residual-connection/version-infographic.png) |
| V05 | **Layer normalization** - Center and scale the features of a small representation. | [Notebook](v05-layer-normalization/building-llm-technologies.ipynb) | [PDF](v05-layer-normalization/version-report.pdf) | [PNG](v05-layer-normalization/version-infographic.png) |
| V06 | **Feed-forward network** - Apply a two-stage transformation with a nonlinear activation between stages. | [Notebook](v06-feed-forward-network/building-llm-technologies.ipynb) | [PDF](v06-feed-forward-network/version-report.pdf) | [PNG](v06-feed-forward-network/version-infographic.png) |
| V07 | **Transformer block** - Combine the preceding operations into one illustrative post-normalization block. | [Notebook](v07-transformer-block/building-llm-technologies.ipynb) | [PDF](v07-transformer-block/version-report.pdf) | [PNG](v07-transformer-block/version-infographic.png) |
| V08 | **Logits and softmax** - Convert raw next-token scores into a normalized distribution. | [Notebook](v08-logits-and-softmax/building-llm-technologies.ipynb) | [PDF](v08-logits-and-softmax/version-report.pdf) | [PNG](v08-logits-and-softmax/version-infographic.png) |
| V09 | **Temperature** - Demonstrate how rescaling the same logits changes the distribution's concentration. | [Notebook](v09-temperature/building-llm-technologies.ipynb) | [PDF](v09-temperature/version-report.pdf) | [PNG](v09-temperature/version-infographic.png) |
| V10 | **Top-k and top-p sampling** - Compare fixed-count and cumulative-mass candidate filtering before a possible draw. | [Notebook](v10-top-k-and-top-p-sampling/building-llm-technologies.ipynb) | [PDF](v10-top-k-and-top-p-sampling/version-report.pdf) | [PNG](v10-top-k-and-top-p-sampling/version-infographic.png) |

## Observed results

V09 uses identical logits with two temperatures. The highest token probability changes from about 84.38% to 48.10%, illustrating how temperature changes concentration. In V10, the selected top-k and top-p settings both retain three candidates. The notebook does not draw a random token from either filtered distribution.

## Getting started

### Requirements

Python 3 and Jupyter. The numerical demonstrations use the Python standard library.

Install the main dependencies in a suitable Python environment if running locally. The requirements are indicative, not a version lock.

```bash
pip install jupyter
```

### Data and execution

All examples use values defined in the notebook; no external data, model weights or API key is required.

For the hosted environment, open the Kaggle notebook linked above and attach any required inputs. For local study, clone or download the repository and start Jupyter in the project directory:

```bash
jupyter notebook
```

For example, open:

```text
v10-top-k-and-top-p-sampling/building-llm-technologies.ipynb
```

Read the cells in order. If local paths, dependencies or runtime settings need adjustment for execution, work on a separate copy of the notebook; keep the original export intact.

## Repository structure

The structure below follows the standardized project files. Each version folder keeps the original notebook filename unchanged.

```text
building-llm-technologies/
├── README.md
├── project-report.pdf
├── project-infographic.png
├── v01-causal-mask/
│   ├── building-llm-technologies.ipynb
│   ├── version-report.pdf
│   └── version-infographic.png
├── ...
└── v10-top-k-and-top-p-sampling/
    ├── building-llm-technologies.ipynb
    ├── version-report.pdf
    └── version-infographic.png
```

## Documentation

- [Project report](project-report.pdf) - technical explanation, evidence and interpretation.
- [Project infographic](project-infographic.png) - visual overview of the series.
- Version-specific reports and infographics are linked individually in the version guide.
- Reports and figures interpret the original saved outputs. Cell references use one-based notebook positions, including Markdown cells. The local export is the exact archived version; the Kaggle series link may show a newer revision.

## Limitations

- V03 pairs fixed probabilities; it does not compute trainable query/key/value projections or weighted-value attention heads.
- V07 uses supplied attention output and fixed matrices, rather than training a full Transformer.
- The decoding examples illustrate distributions and filtering, not generation quality or sampled sequences.

## Project status

The ten independent technology demonstrations form a complete documented reference path. The supplied Kaggle notebook exports are preserved byte-for-byte; code, metadata and outputs have not been edited or rerun.

## Related projects

- [Building LLM](https://github.com/lucalullo/building-llm)

## License

This project is licensed under the [MIT License](LICENSE). Third-party datasets, models and dependencies remain subject to their own terms.

## Author

Created by [Luca Lullo](https://github.com/lucalullo).

[Portfolio](https://www.lucalullo.dev/) · [Kaggle](https://www.kaggle.com/lucalullo) · [GitHub](https://github.com/lucalullo)
