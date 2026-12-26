<h1 align="center">Zakaria Ouahabi</h1>

<p align="center"><strong>AI Engineer &amp; Data Scientist</strong></p>

<p align="center"><em>Building AI systems that go beyond the prototype.</em></p>

<p align="center">
  <a href="https://zakilbaki.github.io/Zakaria_Ouahabi/">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/zakaria-ouahabi-2299572a7">LinkedIn</a>
</p>

From retrieval and agentic workflows to predictive modeling, I focus on rigorous evaluation, reliable architectures and reproducible engineering.

Engineering graduate in Data Science and Artificial Intelligence. Open to full-time opportunities in France.

## Featured Projects

### [Adaptive RAG for Financial Intelligence](https://github.com/zakilbaki/rag-cac40)

*LangGraph · Elasticsearch · BGE-M3 · FastAPI · Docker*

An adaptive RAG system for financial document analysis, combining hybrid retrieval, cross-encoder reranking, conditional second-pass retrieval, citation validation and abstention mechanisms.

<p align="center">
  <a href="https://github.com/zakilbaki/rag-cac40"><img src="https://raw.githubusercontent.com/zakilbaki/rag-cac40/main/demo/assets/rag-cac40-demo.gif" alt="RAG-CAC40 walkthrough showing cited financial answers and follow-up questions" width="680"></a>
</p>

- **Corpus:** 3,274 PDF pages, 14,036 chunks and 2,420 extracted financial tables.
- **Held-out evaluation (100 questions):** v5 achieved 91% Page Hit@10 (73/80 annotated cases), 98% LLM-judge-assessed faithfulness and 90% abstention recall (18/20 unanswerable questions).
- **Experimental design:** retrieval ablations, causal error analysis and paired evaluation of single-pass and adaptive RAG architectures.

The faithfulness judge has not been validated by human review.

[Repository](https://github.com/zakilbaki/rag-cac40) · [Evaluation](https://github.com/zakilbaki/rag-cac40#evaluation) · [Full demo](https://raw.githubusercontent.com/zakilbaki/rag-cac40/main/demo/assets/rag-cac40-demo.gif)

### [Agentic Fraud Investigation](https://github.com/zakilbaki/fraud-investigation)

*Microsoft Copilot Studio · Python · CatBoost*

A multi-agent investigation system combining specialist delegation, authenticated tools, transaction-level evidence and document-grounded procedural guidance.

<p align="center">
  <a href="https://github.com/zakilbaki/fraud-investigation"><img src="https://raw.githubusercontent.com/zakilbaki/fraud-investigation/main/docs/assets/demo.gif" alt="Fraud investigation walkthrough with transaction lookup and model scoring in Copilot Studio" width="680"></a>
</p>

- Coordinator and two specialized agents.
- Frozen fraud-scoring model with **98.69% precision** and **84.49% recall** on 298,584 synthetic PaySim test transactions.
- 20 independent evaluation scenarios covering routing, task completion and capability boundaries.
- Versioned evidence and investigation reports.

[Repository](https://github.com/zakilbaki/fraud-investigation) · [Full demo](https://raw.githubusercontent.com/zakilbaki/fraud-investigation/main/docs/assets/demo.gif)

## Selected Work

| Project | Engineering focus |
| --- | --- |
| [Vélib Availability Forecasting](https://github.com/zakilbaki/velib-demand-forecasting) | End-to-end forecasting with PostgreSQL, MLflow, FastAPI and Docker. Reported chronological test RMSE of 2.82 bikes. |
| [PaperPal](https://github.com/zakilbaki/paperpal-rag-assistant) | Scientific-document RAG with semantic retrieval, reranking and page-linked citations. Page Recall@5 of 100% in a small retrieval study (18 answerable questions). |
| [Online Retail Retention](https://github.com/zakilbaki/online-retail-retention) | Customer churn modeling, point-in-time feature engineering, purged temporal validation and cost-sensitive analysis. |
| [Industrial Defect Prediction](https://github.com/zakilbaki/industrial-defect-prediction) | Rare-event classification, process-based features and chronological evaluation of industrial production data. |

## Technical Expertise

**AI Engineering:** Adaptive RAG, agentic systems, tool integration, hybrid retrieval, reranking and LLM evaluation.

**Data Science:** Predictive modeling, feature engineering, forecasting, imbalanced classification and experimental design.

**Software & ML Engineering:** Python, PyTorch, scikit-learn, FastAPI, PostgreSQL, MongoDB, Elasticsearch, Docker, MLflow and GitHub Actions.
