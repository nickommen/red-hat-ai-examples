# Run knowledge tuning on Red Hat OpenShift AI with InstructLab

This AI quickstart shows how to inject domain-specific knowledge into an AI model on **Red Hat® OpenShift® AI** using InstructLab. Walk through a FINTRAC/AML compliance use case with Jupyter notebooks.

## Table of contents

- [Detailed description](#detailed-description)
- [See it in action](#see-it-in-action)
- [Architecture diagrams](#architecture-diagrams)
- [Requirements](#requirements)
- [Deploy](#deploy)
- [Delete](#delete)
- [Reference](#reference)
- [Guided experience](#guided-experience)
- [Tags](#tags)

## Detailed description

A Canadian bank wants its employees to use an internal chatbot to get accurate information about client identification methods required by the Financial Transactions and Reports Analysis Centre of Canada (FINTRAC). A general-purpose language model lacks the specific knowledge of Canadian anti-money laundering (AML) regulations and may give generic or incorrect answers. This quickstart shows how to fine-tune a base model on official FINTRAC guidance so it provides accurate, context-specific answers.

You complete six sequential steps in an OpenShift AI workbench: base model evaluation, data processing (Docling, chunking, seed dataset), knowledge generation (Q&A expansion with an LLM teacher), knowledge mixing (training mixes), model training (fine-tuning), and evaluation. The example uses a teacher-student setup: the student (base) model is `RedHatAI/Llama-3.1-8B-Instruct` and the teacher is `openai/gpt-oss-120b`. Both are open-source; no API keys are required.

## See it in action

*Optional: add a link to an Arcade or video when available.*

## Architecture diagrams

*Figure 1. End-to-end workflow overview*

![Diagram of the knowledge-tuning workflow from base model evaluation through data processing, knowledge generation, mixing, training, and evaluation](docs/images/overall-flow.png)

*Figure 2. End-to-end workflow details*

![Diagram showing detailed steps for each phase of the knowledge-tuning pipeline](docs/images/detailed-flow.png)

## Requirements

### Notes on requirements

Your Red Hat OpenShift cluster administrator must configure a persistent volume and GPU, and an OpenShift AI administrator must create a hardware profile with the resources below. GPUs are optional for data processing and mixing notebooks but required for model training.

### Minimum hardware requirements

- Persistent volume: 200 GB or greater.
- NVIDIA GPU: for full model training, at least one NVIDIA A100 40 GB or similar; for smaller student models, 8–16 GB GPU.
- Hardware profile (to be created by OpenShift AI administrator):
  - CPU: request 100 cores, limit 100 cores.
  - Memory: request 100 GiB, limit 100 GiB.
  - NVIDIA GPU: request 1, limit 1.

See [Enabling accelerators in Red Hat OpenShift AI](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.0/html/working_with_accelerators/enabling-accelerators_accelerators) and [Creating a hardware profile in Red Hat OpenShift AI](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.0/html/working_with_accelerators/working-with-hardware-profiles_accelerators).

### Minimum software requirements

- Red Hat OpenShift AI (tested with self-managed 3.0; see OpenShift AI documentation for your version).
- Workbench image: **Jupyter | Minimal | CUDA | Python 3.12**, version 2025.2 (or later as supported).

## Deploy

1. **Create a project** in OpenShift AI (Projects → Create project).
2. **Create a workbench** in that project: choose the **Jupyter | Minimal | CUDA | Python 3.12** image (e.g. 2025.2), select the hardware profile created by your administrator, then create the workbench.
3. **Open JupyterLab** from the workbench link, then clone the repository:
   - Use **Git → Clone** and enter: `https://github.com/red-hat-data-services/red-hat-ai-examples.git`
   - After cloning, open **`examples/knowledge-tuning/knowledge-tuning`** (the folder that contains the step subfolders 00_Setup, 01_Base_Model_Evaluation, and so on).
4. **Start with Setup**: open [Setup](knowledge-tuning/00_Setup/00_Setup_README.md) and follow the instructions. Then follow the [Guided experience](#guided-experience) steps in order.

## Delete

- In OpenShift AI, delete the workbench when finished (Workbenches → select workbench → Delete).
- Optionally delete the project (Projects → select project → Delete) to remove all associated resources.

## Reference

- [InstructLab methodology](https://github.com/instructlab/instructlab).
- [Red Hat OpenShift AI documentation](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/).
- [Red Hat AI examples repository](https://github.com/red-hat-data-services/red-hat-ai-examples) (this repository).

## Guided experience

Complete the steps in order. Each step has a README and, where applicable, a Jupyter notebook.

1. [Setup](knowledge-tuning/00_Setup/00_Setup_README.md) — Configure project, workbench, and clone the repo.
2. [Base Model Evaluation](knowledge-tuning/01_Base_Model_Evaluation/01_Base_Model_Evaluation_README.md) — Evaluate the base model before training.
3. [Data Processing](knowledge-tuning/02_Data_Processing/02_Data_Processing_README.md) — Convert content to structured Markdown, chunk text, create seed dataset.
4. [Knowledge Generation](knowledge-tuning/03_Knowledge_Generation/03_Knowledge_Generation_README.md) — Generate Q&A pairs with the teacher model.
5. [Knowledge Mixing](knowledge-tuning/04_Knowledge_Mixing/04_Knowledge_Mixing_README.md) — Combine Q&A and summaries into training mixes.
6. [Model Training](knowledge-tuning/05_Model_Training/05_Model_Training_README.md) — Fine-tune the model with the training mixes.
7. [Evaluation](knowledge-tuning/06_Evaluation/06_Evaluation_README.md) — Run the trained model and evaluate against test data.

## Tags

- **Industry**: Financial services
- **Product**: OpenShift AI
