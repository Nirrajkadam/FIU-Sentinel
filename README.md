# FIU-Sentinel

FIU-Sentinel helps an investigator trace connections between accounts and search transaction notes. It stores transactions in SQLite, builds a NetworkX graph and combines the retrieved evidence in a report. You can ask questions from the command line or the Streamlit dashboard.

## How the GraphRAG and multi-agent pipeline works

GraphRAG combines graph retrieval with text search to give the report generator evidence for a question. The CLI and dashboard use the same sequence.

1. **Ingest transactions.** [The ingestion service](ingestion/ingest.py) reads one JSON record per line from an HTTP stream. A worker takes records from a queue, writes transfers to SQLite and records account relationships such as devices, IP addresses and identifiers found in notes. The transaction ID is the primary key, so repeated IDs do not create duplicate ledger rows.
2. **Build the graph.** [GraphBuilder](graph/graph_builder.py) reads the ledger and relationships into a NetworkX multigraph. Each transfer is a directed edge keyed by transaction ID. Accounts also link to shared attributes, so two accounts can be connected through a device even if they never paid each other.
3. **Parse the question.** [PlannerAgent](agents/planner_agent.py) uses regular expressions and keywords to identify account IDs such as `CUST-00001` and `EXT-00002` and select a search term. The first two IDs become the source and target.
4. **Retrieve evidence.** [HybridRetriever](retrieval/hybrid_retriever.py) searches notes for every question. With two IDs it also requests one shortest path. With at least one ID it adds the first account’s transaction timeline and [rule-based risk score](risk/scoring.py). The rules check for patterns such as circular transfers, split payments, rapid transactions and shared devices.
5. **Write and save the report.** [ExplanationAgent](agents/explanation_agent.py) sends the question and evidence to a configured model or uses a local Markdown template. [MemoryAgent](agents/memory_agent.py) saves the question, report, risk score and confidence in SQLite.

Two details matter when interpreting a report.

- [Path search](retrieval/graph_retriever.py) uses an undirected view of the graph. Check the original sender, recipient and timestamps before treating a path as a sequence of payments.
- [Note search](retrieval/vector_retriever.py) filters candidates with SQL `LIKE`, then ranks them by cosine similarity using `all-MiniLM-L6-v2`. If the model cannot load, the code uses hashed word counts. Note matches can come from anywhere in the ledger.

## Run locally

From the repository root, install the dependencies in a Python virtual environment.

```sh
python -m pip install -r requirements.txt
```

[DatabaseManager](database/db_manager.py) creates `transactions.db` from [the schema](database/schema.sql) on first use. A fresh checkout starts with an empty ledger. The graph exports do not populate the database.

Leave `GEMINI_API_KEY` and `OPENAI_API_KEY` unset to use the local report template. With keys set, the application can send retrieved transaction data to Gemini or OpenAI.

### Sample Input

To try a memo search without the live feed, run this Python snippet from the repository root in a fresh checkout. It adds one synthetic transaction.

```python
from database.db_manager import DatabaseManager

db = DatabaseManager()
db.insert_transaction({
    "txn_id": "DEMO-001", "from_id": "CUST-00001", "to_acct_id": "EXT-00002",
    "amount": 125.0, "note": "invoice",
    "txn_timestamp": "2025-01-01T10:00:00",
    "system_timestamp": "2025-01-01T10:00:01"
})
```

Then run the CLI with both API keys unset.

```sh
python query.py -q "Show invoice payments"
```

### Sample Output

The planner selects `invoice` as the search term. This excerpt from the local report shows the matching record.

```text
#### 3. Transaction Details & Fund Flow
- TXN: DEMO-001 | From: CUST-00001 | To: EXT-00002 | Amount: $125.00 | Note: invoice
```

The question contains no account ID, so this example only searches notes. To explore the graph in the dashboard, ask `What is the path between CUST-00001 and EXT-00002?` using the same record.

## Live ingestion and dashboard

Set `STREAM_URL` in [config.py](config.py) to a compatible transaction feed before starting either command. The feed must be reachable to ingest new records.

| Command | What it does |
| --- | --- |
| `python populate_db.py` | Runs ingestion for 25 seconds, builds the graph, saves risk scores and alerts, and writes `graph.gexf` and `graph.json`. This overwrites the existing exports. |
| `streamlit run app.py` | Starts the dashboard and begins ingestion in the background. Use **Live Ingestion Status** to pause the feed and **Sync Graph** to rebuild the graph from SQLite. |

## Code layout

| Path | Purpose |
| --- | --- |
| [query.py](query.py), [app.py](app.py), [ui/](ui/) | Command-line interface and Streamlit screens |
| [populate_db.py](populate_db.py), [ingestion/](ingestion/), [database/](database/) | Feed processing, entity extraction and SQLite storage |
| [graph/](graph/), [retrieval/](retrieval/), [risk/](risk/) | Graph construction, evidence retrieval and scoring |
| [agents/](agents/), [llm/](llm/), [reports/](reports/) | Question planning, model clients, investigation history and report generation |
