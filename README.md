# Agentic Financial Risk Assistant

An AI-powered financial assistant built using **Agentic AI, Retrieval-Augmented Generation (RAG), and Text-to-SQL** to support portfolio analysis, risk assessment, and personalized investment planning.

The project demonstrates how Large Language Models (LLMs), intelligent agents, and structured financial data can work together to create an interactive financial analysis assistant.

**Developed by Sanket Patil**

---

## Key Features

- **Agent-Based Architecture:** Uses LangChain to coordinate AI agents and financial tools.
- **Portfolio Analysis:** Retrieves client portfolio information from structured financial data sources.
- **Intent Detection:** Identifies user requests related to risk analysis and investment planning.
- **RAG-to-SQL Integration:** Uses Vanna to translate natural-language questions into SQL queries.
- **Conversation Memory:** Uses ChromaDB and LangChain memory components to maintain user-specific conversation context.
- **Investment Planning:** Provides investment planning responses based on available portfolio and goal information.
- **Flask Web Application:** Provides a web interface and REST API for interacting with the assistant.
- **Microsoft Fabric Integration:** Supports financial data retrieval through Microsoft Fabric and SQL Server connectivity.

---

## System Architecture

The application combines an AI agent, financial tools, conversation memory, and a structured data layer.

### Main Components

1. **User Interface:** Accepts financial questions through a web interface.
2. **Flask Backend:** Handles user requests and API communication.
3. **Intent Detection:** Identifies the type of financial request.
4. **LangChain Agent:** Selects and executes relevant tools.
5. **ChromaDB Memory:** Stores conversation and portfolio-related context.
6. **RAG-to-SQL Layer:** Converts natural-language questions into SQL queries.
7. **Financial Database:** Stores clients, portfolios, assets, financial goals, and risk metrics.

### Architecture Diagram

![System Architecture](Architecture%20Diagram.png)

---

## Application Preview

![Application Demo](DEMO%20PAGE.png)

---

## Example Use Case

**User Query:**

"I want to invest for buying a house."

### Workflow

1. The user submits a financial query.
2. The application identifies the user's intent.
3. The AI agent selects the appropriate financial tools.
4. Portfolio information can be retrieved through the financial data layer.
5. Conversation context is maintained using memory components.
6. The assistant generates a response based on the available information.

### Expected Response Areas

- Portfolio information
- Risk-related insights
- Financial goal context
- Investment planning suggestions

**Note:** Risk calculations and investment recommendations in the current implementation include simplified prototype logic. They should not be treated as validated financial advice.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Backend | Flask |
| AI Framework | LangChain |
| Large Language Model | OpenAI |
| RAG / Text-to-SQL | Vanna |
| Vector Database | ChromaDB |
| Data Processing | Pandas |
| Database | Microsoft SQL Server |
| Cloud Platform | Microsoft Fabric |
| Authentication | Azure Identity |
| Frontend | HTML, CSS, JavaScript |

---

## Project Structure

```text
Agentic-Financial-Risk-Assistant/
│
├── Agent/
│   ├── agent.py
│   ├── intent.py
│   ├── memory.py
│   └── tools.py
│
├── CreateDataWarehouse/
│   └── InsertToSQL.py
│
├── FinancialGoals/
│   └── RAGToSQL/
│       ├── FabricsRAG.py
│       ├── InferenceRAG.py
│       ├── TrainRAG.py
│       ├── VisualizeRAG.py
│       ├── Helper/
│       └── TrainingRAG-Artifact/
│
├── templates/
│
├── app.py
├── connection.py
├── requirements.txt
├── .gitignore
├── Architecture Diagram.png
├── DEMO PAGE.png
└── README.md
```

---

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/sanket636/Agentic-Financial-Risk-Assistant.git
cd Agentic-Financial-Risk-Assistant
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root and configure the required credentials.

Example:

```env
OPENAI_API_KEY=your_openai_api_key
OPENAI_MODEL=gpt-4o-mini
```

For the advanced setup, configure the required Microsoft Fabric and database credentials separately.

**Security:** Never commit `.env` files, API keys, database passwords, or access tokens to GitHub.

### 5. Run the Application

```bash
python app.py
```

### 6. Access the Application

Open your browser and navigate to:

```text
http://127.0.0.1:7001/
```

---

## Advanced Setup: Microsoft Fabric and RAG-to-SQL

The project includes integration components for Microsoft Fabric and SQL Server.

The advanced workflow involves:

1. Configuring Microsoft Fabric connection details.
2. Setting up Azure authentication.
3. Configuring the SQL Server connection.
4. Providing the required OpenAI API credentials.
5. Preparing database schema and documentation.
6. Training the Vanna RAG-to-SQL component.

Run the training script after configuring the required dependencies and database access:

```bash
python FinancialGoals/RAGToSQL/TrainRAG.py
```

**Note:** The advanced configuration requires valid cloud credentials, database access, and the appropriate SQL Server ODBC driver.

---

## Database Overview

The financial data model includes the following entities:

- Clients
- Portfolios
- Assets
- Portfolio Assets
- Financial Goals
- Risk Assessment Metrics
- Risk Profile Mapping
- Historical Projections

These entities support portfolio-related queries, financial goal analysis, and risk-related information retrieval.

---

## Future Enhancements

- Integration with real-time market data APIs.
- Advanced financial risk models such as Value at Risk (VaR) and GARCH.
- Improved portfolio optimization algorithms.
- Enhanced investment recommendation workflows.
- Interactive financial analytics dashboards.
- Cloud deployment using Microsoft Azure.
- Improved security, authentication, and user management.

---

## Author

**Sanket Patil**

- GitHub: [sanket636](https://github.com/sanket636)
- Project Repository: [Agentic Financial Risk Assistant](https://github.com/sanket636/Agentic-Financial-Risk-Assistant)

---

## Disclaimer

This project is developed for educational and demonstration purposes. Its outputs are not professional financial advice, and investment decisions should not be made solely on the basis of this application.