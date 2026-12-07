# CoViCT-Net

AI-assisted analysis of chest CT scans for COVID-19 patterns. An open-source research and learning project, built step by step from a baseline model to a full web application.

**Status: early development (Phase 0, foundations).** The project is being set up. Nothing here is ready for real use yet.

> **Not a medical device.** CoViCT-Net is an educational and research project. It must not be used to diagnose, treat or make decisions about anyone's health. If you have health concerns, talk to a qualified medical professional.

## What is CoViCT-Net?

A chest CT scan is a stack of images that shows the inside of the lungs. COVID-19 pneumonia can leave visible patterns in those images, and machine learning models can learn to spot them.

CoViCT-Net aims to make that idea usable end to end: you upload a CT slice on a web page, and the app returns an AI-generated estimate of whether the image shows COVID-19-like patterns, together with how confident the model is.

The goal is not only a model. It is a complete, well-engineered system: data pipeline, trained model, API, web interface, tests and documentation, all in the open.

## Who is it for?

- Learners who want to see how an ML project grows from a notebook into a real application.
- Developers and researchers who want a clean reference for medical-imaging classification with modern Python tooling.
- Not for patients or clinicians as a diagnostic tool.

## How it will work

```mermaid
flowchart LR
    A[User uploads CT slice] --> B[Web frontend]
    B --> C[REST API]
    C --> D[Input check]
    D --> E[Model inference]
    E --> F[Result with confidence]
```

1. **Upload.** The user selects a CT image in the browser.
2. **Check.** The API verifies the file is a valid image and that it actually looks like a chest CT slice, so random photos are rejected instead of being forced into a prediction.
3. **Analyse.** A fine-tuned deep learning model scores the image.
4. **Explain.** The result is shown with class probabilities and, later, a heatmap of the regions that influenced the prediction.

## Roadmap

- [ ] **Phase 0, foundations:** project setup with uv and Python 3.12, repository docs, data download and exploration.
- [ ] **Phase 1, baseline model:** transfer-learning classifier, patient-level data split, saved model, first metrics.
- [ ] **Phase 2, reliable evaluation:** precision, recall and confusion matrix, error analysis, calibration, model card.
- [ ] **Phase 3, backend API:** `/predict` and `/health` endpoints, input validation, automated tests, Docker image.
- [ ] **Phase 4, web frontend:** upload page, result view, explainability heatmaps.
- [ ] **Phase 5, production hardening:** CI pipeline, logging, privacy-first handling of uploads, deployment.

Results will be published here only after they have been measured. No numbers are claimed yet.

## Planned tech stack

The stack below is the current plan and may change as the project evolves.

| Area             | Choice                                 |
| ---------------- | -------------------------------------- |
| Language         | Python 3.12                            |
| Package manager  | [uv](https://docs.astral.sh/uv/)       |
| Machine learning | PyTorch and torchvision (planned)      |
| Backend API      | FastAPI (planned)                      |
| Frontend         | To be decided                          |
| Packaging        | Docker (planned)                       |
| Quality          | pytest, ruff, GitHub Actions (planned) |

## Getting started

### Requirements

- [uv](https://docs.astral.sh/uv/getting-started/installation/). It installs the right Python version for you.
- Python 3.12 (pinned in `.python-version`)

### Setup

```bash
git clone https://github.com/<your-username>/CoViCT-Net.git
cd CoViCT-Net
uv sync
uv run python main.py
```

`main.py` is currently the starter entry point and will be replaced as the phases above are completed.

## Planned project structure

```
.
├── src/covict_net/        Python package: data, model, training, inference
├── api/                   Backend service (Phase 3)
├── web/                   Frontend (Phase 4)
├── notebooks/             Exploration and experiments
├── tests/                 Automated tests
├── docs/                  Architecture notes, model card, dataset notes
├── pyproject.toml         Project metadata and dependencies
├── uv.lock                Locked dependency versions
├── .python-version        Pinned Python version
└── README.md
```

## Responsible use and known limitations

- **Research only.** Predictions are statistical estimates from a model trained on public data. They are not a medical opinion.
- **Patient-level splitting.** CT datasets contain many near-identical slices per patient. Training and test data will be split by patient, not by slice, so that reported accuracy is not inflated by leakage.
- **Limited data.** Public datasets come from a small number of hospitals and scanners. The model may perform worse on images from other sources.
- **Single slice.** The model looks at one slice at a time, while a clinical assessment considers the whole scan, symptoms and lab results.
- **Privacy by design.** The goal is to process uploads in memory and not store them by default. Do not upload real patient data to any public demo.

## Contributing

Contributions are welcome. Please open an issue to discuss a change before sending a pull request. A `CONTRIBUTING.md` with the full guidelines will be added soon.

## License

Released under the MIT License. See `LICENSE` for details.

## Acknowledgements

Datasets, pretrained models and papers used by this project will be credited here together with their licences.
