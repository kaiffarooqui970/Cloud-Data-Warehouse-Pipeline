ecommerce-data-pipeline
🚀 Project Overview
A scalable ELT (Extract, Load, Transform) pipeline designed to ingest raw e-commerce transaction data and store it in a cloud-native data warehouse. This project demonstrates the ability to bridge the gap between raw, messy local files and structured, queryable data in Google BigQuery.

🛠 Tech Stack
Language: Python

Cloud Data Warehouse: Google BigQuery

Data Processing: Pandas

Infrastructure & Security: Google Cloud IAM, Service Account Authentication

Workflow: Local-to-Cloud ELT Pipeline

🏗 Architecture
Extract: Ingests raw CSV datasets (Orders & Customers) from local storage.

Load: Authenticates via Google Service Account (IAM) and loads data into BigQuery using the google-cloud-bigquery library.

Transform (Future State): Designed for modularity to support SQL-based transformations within BigQuery.

📂 Project Structure
Plaintext
ecommerce-data-pipeline/
├── data/
│   └── raw/           # Stores raw Olist CSV files
├── scripts/
│   └── load_data.py   # Main pipeline orchestration script
├── venv/              # Isolated environment for dependencies
└── requirements.txt   # Project dependencies
⚙️ How to Run
Clone the repository:

Bash
git clone https://github.com/yourusername/ecommerce-data-pipeline.git
Setup Environment:

Bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
Configure Authentication:

Place your service_account.json in the /scripts folder.

Export the credentials path:

Bash
export GOOGLE_APPLICATION_CREDENTIALS="scripts/service_account.json"
Execute:

Bash
python3 scripts/load_data.py
💡 Key Challenges & Learnings
Authentication Security: Implemented least-privilege principles by configuring Google Cloud IAM roles specifically for the Service Account rather than using personal credentials.

Data Integrity: Used WRITE_TRUNCATE dispositions to ensure the pipeline is idempotent and safe for repeated runs.

Error Handling: Troubleshooted environment-specific path issues and API authorization errors, gaining deep familiarity with Google Cloud Console logs.
