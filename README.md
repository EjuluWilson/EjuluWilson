# Wilson Ejulu

### Data scientist and AI engineer. I train models, build AI assistants, and ship the products that put them to work.

At UNHCR, the UN Refugee Agency, I designed and built a **live early-warning platform covering 25 countries**, from a pipeline processing about 2 million records to the map in the browser. At Carnegie Mellon, where I earned my MSc in Engineering Artificial Intelligence, I was the primary developer of **an AI assistant that writes, runs and corrects Python code**.

**[See the live platform](https://clifdew-grid-dashboard.unhcr.org)** · **[See the AI assistant](#an-ai-assistant-that-writes-runs-and-corrects-python-code)** · **[LinkedIn](https://www.linkedin.com/in/ejuluwilson)** · **[Email me](mailto:wejulu@alumni.cmu.edu)**

## An AI assistant that writes, runs and corrects Python code

**JupyterBuddy** lets you work with a Jupyter notebook in plain language. Below, it hits an error while calculating correlations on mixed data. It identifies the problem, selects the numerical columns, reruns the code and produces the heatmap.

<img src="assets/jupyterbuddy-demo.gif" alt="JupyterBuddy hits an error in a notebook, corrects its own code and produces a correlation heatmap" width="100%">

<sub>Team demonstration, shown at 2x speed.</sub>

I was the primary developer in a four-person MSc capstone team. The capstone also included document retrieval, using SentenceTransformers embeddings and FAISS indexes.

**Code:** [backend](https://github.com/CMU-MSEAI-2025-CAP-JupyterTeam/juppyterBuddy-backend) · [JupyterLab extension](https://github.com/CMU-MSEAI-2025-CAP-JupyterTeam/JupyterBuddy-frontend)

`LangGraph` `LangChain` `FastAPI` `WebSockets` `React` `TypeScript`

## A live early-warning platform across 25 countries

**CLIFDEW-GRID** combines about 2 million climate, conflict and population records, going back to 2000, with predictions from UNHCR's modelling team. I designed and built the platform end to end: the Databricks pipeline, the API, the interactive map, single sign-on and deployment. I also cut one key data request from 25.9 seconds to under 0.2.

<a href="https://clifdew-grid-dashboard.unhcr.org"><img src="assets/clifdew-grid.png" alt="CLIFDEW-GRID map showing accumulated drought across Central and East Africa" width="100%"></a>

**[Open the live platform](https://clifdew-grid-dashboard.unhcr.org)**

`Python` `PySpark` `Databricks` `FastAPI` `React` `TypeScript` `MapLibre` `Docker` `Azure`

## Machine learning and applied data science

- **Speech recognition** (Carnegie Mellon). Implemented an encoder-decoder Transformer in PyTorch, trained it on 100 hours of LibriSpeech audio with a joint CTC and cross-entropy loss, and evaluated it on character error rate.
- **Face classification and verification** (Carnegie Mellon). Experimented with convolutional and residual networks and ArcFace loss across 8,631 identities, and evaluated verification with ROC-AUC, equal error rate and true positive rates at fixed false positive rates.
- **AI quality assurance** (UNHCR). Built a Python package that checks AI-suggested article classifications against a versioned taxonomy, ties each decision to its source and records the approved evidence. 405 automated tests.
- **Satellite analysis** (Uganda). Processed Sentinel-1 radar imagery to map wetland change across five districts. The analysis identified 71 candidate restoration sites, including all 32 proposed by district authorities. Restoration programmes followed, based on the GIS work we did.

## Technical skills

| | |
| --- | --- |
| **AI and machine learning** | PyTorch, scikit-learn, LangGraph, LangChain, retrieval-augmented generation |
| **Data engineering** | Python, SQL, PySpark, PostgreSQL/PostGIS, Databricks (Certified Data Engineer Associate) |
| **Products** | FastAPI, React, TypeScript, Power BI, interactive maps |
| **Cloud and delivery** | Azure, Docker, GitHub Actions, automated testing |

## Get in touch

Have a data or AI problem that needs to become a working product? **[Email me](mailto:wejulu@alumni.cmu.edu)** or find me on **[LinkedIn](https://www.linkedin.com/in/ejuluwilson)**.
