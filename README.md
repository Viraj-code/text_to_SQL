# 🧠 Text-to-SQL Agent (IDE-Integrated Data Assistant)

An AI-powered agent that converts **natural language into complex SQL queries and returing response in Natural Language** — designed with a future vision of integration into modern **agentic IDEs like Cursor and Windsurf**.

---

## 🚀 Overview

As an AI Analyst, a major part of the workflow involves:

- Investigating data discrepancies  
- Writing complex SQL queries  
- Switching between codebase and database tools  

This context switching slows down analysis and increases turnaround time.

👉 This project solves that by enabling **natural language to SQL conversion**, reducing query-writing effort and improving productivity.

---

## 🎯 Problem Statement

In real-world workflows:

- Analysts work inside IDEs  
- Databases are accessed separately (Postgres / DBMS tools)  
- Writing complex queries takes time  
- Constant tool-switching reduces efficiency  

💥 Result: Slower debugging and delayed issue resolution

---

## 💡 Current Solution

This project provides:

- 🗣️ Natural language input  
- 🧠 SQL query generation  
- 🗄️ Query execution  
- 📊 Human-readable output  

---

## 🏗️ Features

- 🔍 Natural language → SQL conversion  
- 🧠 Schema-aware query generation  
- 🔗 Handles joins, filters, aggregations  
- ⚡ Works with SQLite (Chinook DB)  
- 📊 Returns results in readable format  

---

## 🛠️ Tech Stack

- Python  
- LLM (for query generation)  
- SQLite (Chinook DB)  
- Jupyter Notebook  

---

## ⚙️ How It Works

1. User inputs natural language query  
2. Agent converts it into SQL  
3. SQL is executed on database  
4. Results are returned in human-readable format  

---

## 🧪 Example

**Input:**
Find top 5 customers by revenue

**Generated SQL:**
SELECT c.CustomerId, c.FirstName, c.LastName, SUM(i.Total) AS TotalSpent
FROM Customer c
JOIN Invoice i ON c.CustomerId = i.CustomerId
GROUP BY c.CustomerId
ORDER BY TotalSpent DESC
LIMIT 5;

---

## 📂 Project Structure

├── agent.ipynb  
├── Chinook.db  
├── README.md  

---

## ▶️ Setup & Installation

```bash
git clone https://github.com/your-username/text-to-sql-agent.git
cd text-to-sql-agent
pip install -r requirements.txt
jupyter notebook agent.ipynb
```

---

## 🔮 Future Scope

This project is being extended to support:

- 🔌 MCP (Model Context Protocol) server integration  
- 🧑‍💻 Integration with agentic IDEs like Cursor and Windsurf  
- ⚡ Direct database querying from within IDE  
- 📊 Faster debugging and analytics workflows  

---

## 🤝 Contributing

Contributions are welcome!

---

## 👨‍💻 Author

Gopal Vashishth  
AI Analyst | Agentic AI  
