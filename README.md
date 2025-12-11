🚀 How to Run the Project

The project is simple to start and requires minimal setup. Follow the steps below to run the workflow engine on your local machine.

1. Prerequisites

Ensure the following are installed:

Python 3.9+

pip (Python package manager)

(Optional) A virtual environment such as venv or conda

2. Installation and Environment Setup
Step 1 — Clone or download the project
git clone <your_repo_url>
cd <project_folder>

Step 2 — Install required dependencies

The project uses FastAPI, SQLAlchemy, WebSockets and supporting libraries. Install everything using:

pip install -r requirements.txt

Step 3 — Start the FastAPI server

Run the application using:

python run.py


This launches the server at:

http://127.0.0.1:8000

3. Testing and Executing Workflows

The system includes an integrated testing interface using Swagger UI, enabling workflow execution without writing code.

Open Swagger UI

Navigate to:

http://127.0.0.1:8000/docs


Here you can see:

All available API endpoints

Request/response formats

Interactive controls for testing workflows

Running the Sample “Code Review Agent” Workflow

Go to POST /graph/run

Click Try it out

Enter a request body such as:

{
  "graph_id": "code_review_agent",
  "initial_state": {
    "raw_code": "def hello(): print(1)"
  }
}


Execute the request

Copy the returned "run_id"

Navigate to GET /graph/state/{run_id} to view:

Execution status (running, completed, failed)

Step-by-step node execution history

Updated state after each node

⚙️ What the Workflow Engine Supports

This workflow engine is built to demonstrate a scalable and flexible automation model. Below are the core capabilities of the system.

1. Node-Based Execution Model

A workflow is defined as a set of nodes, where each node:

Is a Python function

Accepts and modifies a shared state dictionary

Performs a clearly defined operation

This model keeps workflows clean, debuggable, and predictable.

2. Directed Edges, Branching, and Conditional Logic

The engine supports various execution patterns:

Linear step execution

Conditional branching using dynamic edges

Loops and iterative cycles until a condition is satisfied

Termination nodes that finalize workflow runs

This makes it suitable for constructing rule-based agents and multi-step automation pipelines.

3. Persistent Workflow State

State is not kept in memory alone. Every execution writes to a SQLite database, enabling:

Full history replay

Debugging failed workflows

Transparency of state transitions

Restart or re-evaluation if needed

The engine logs:

Node executed

Timestamp

State before/after node

Conditional decisions

4. Asynchronous Execution Architecture

Workflows run in the background (async), ensuring:

The API responds instantly with a run_id

Long workflows do not block other users

Multiple concurrent runs are supported

This makes the system practical for production-style asynchronous workloads.

5. API-Driven Design with FastAPI

The engine provides:

Clean REST endpoints

Automatic validation using Pydantic

Swagger documentation

Easy integration into larger systems

This design also allows external services to trigger workflow executions programmatically.

6. Execution History and Observability

The engine stores execution metadata so that users can:

Inspect every node that ran

View intermediate states

Understand why certain branches were taken

Audit workflow decisions

This is essential for transparency and debugging.

🔧 What I Would Improve With More Time

While the engine is functional, scalable, and well-structured, several enhancements could significantly improve usability, flexibility, and performance.

1. JSON-Based Workflow Definition (Dynamic DSL)

Currently, workflows are defined directly in Python code.
With more time, I would introduce a Domain Specific Language (DSL) so workflows can be defined like:

{
  "nodes": [...],
  "edges": [...],
  "conditions": [...]
}


This would allow:

User-defined workflows via API

No server restarts for new workflows

Faster iteration and configuration

2. Distributed Task Queue Support

FastAPI’s background tasks are suitable for demos but not large-scale processing.

I would integrate:

Celery

Redis Queue (RQ)

RabbitMQ

Kafka-based async pipelines

Benefits:

Horizontal scaling

Better parallelism

Retry policies for failed tasks

Reliable job queue persistence

3. Real-Time Workflow Visualization

A UI built with React Flow or D3.js could display:

Node graph

Real-time transitions

Execution logs

State changes

This significantly improves developer experience and debugging.

4. Advanced Error Handling and Recovery

Enhancements could include:

Pause workflow on error

Manual resume via API

Partial re-execution from checkpoints

Custom failure strategies (skip, retry, compensate)

Useful for long-running, sensitive workflows.

5. Auth, RBAC, and Access Control

To support enterprise use:

Role-based permissions

API authentication (JWT / OAuth2)

Audit logging

Multi-user project isolation

6. Plugin System for Extensibility

Allow users to drop in new node modules without modifying core engine code.
This would make the engine suitable for:

AI agents

ETL pipelines

Automation bots

Monitoring systems

7. Performance Optimization

Potential improvements:

Parallel node execution where allowed

Caching results of deterministic nodes

Optimized state diffing for lower DB overhead

📌 Conclusion

This workflow engine demonstrates how automated multi-step logic can be orchestrated efficiently using Python and FastAPI.
With additional time for improvements, it could evolve into a flexible, production-ready orchestration framework suitable for real-world automation, AI agent workflows, and enterprise integrations.