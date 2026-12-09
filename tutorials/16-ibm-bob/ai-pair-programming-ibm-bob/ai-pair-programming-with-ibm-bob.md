# AI pair programming with IBM Bob: Building a simple To-Do API

## Introduction

AI pair programming is transforming how developers design, implement, test and maintain software by enabling collaboration with AI-powered coding assistants. Instead of working independently, developers can work alongside an AI assistant that supports them throughout the software development lifecycle.

In this tutorial, we will use IBM Bob to build a simple To-Do API using FastAPI and an in-memory data store. Rather than acting solely as a code generation tool, Bob functions as an AI pair programming assistant embedded directly into the developer workflow. From understanding requirements and generating code to explaining implementations, creating tests and generating documentation, Bob assists developers throughout the development process.

By the end of this tutorial, you will learn how IBM Bob can help developers:

- Translate requirements into code
- Create and refine implementation plans
- Explain generated implementations
- Improve code quality
- Generate unit tests
- Create technical documentation

## Prerequisites

Before starting, ensure you have:

- IBM Bob installed and configured
- Python 3.10 or later
- Basic Python knowledge
- Basic understanding of REST APIs

## Understanding AI pair programming with IBM Bob

IBM Bob provides an AI-assisted development experience directly within the Visual Studio Code workspace. Rather than operating as a standalone code generator, Bob participates throughout the software development lifecycle and helps developers remain within their existing environment.

Bob can assist developers with:

- Understanding requirements
- Planning implementation tasks
- Generating application code
- Explaining generated code
- Suggesting improvements
- Generating tests
- Creating documentation

Unlike traditional code completion tools, Bob acts as a collaborative development partner that supports developers across multiple stages of software engineering.

## Pair programming workflow

The workflow used throughout this tutorial is:

```text
Requirements
     ↓
Bob Creates a Plan
     ↓
Developer Reviews and Approves
     ↓
Bob Generates Code
     ↓
Developer Reviews Output
     ↓
Run and Validate
     ↓
Bob Explains the Implementation
     ↓
Generate Tests
     ↓
Generate Documentation
```

This workflow combines AI assistance with human review and validation.

## Step 1: Open IBM Bob

Launch Visual Studio Code and open IBM Bob.

Bob provides an AI-assisted development experience directly inside the VS Code workspace. Developers can collaborate with Bob while writing code, reviewing generated changes, and validating implementations without leaving their development environment.

Throughout this tutorial, Bob will act as an AI pair programming assistant, helping with planning, implementation, testing and documentation.

![IBM Bob open in Visual Studio Code](assets/image1.png)

## Step 2: Define the application requirements

In the Bob chat window, enter the following prompt:

```text
Create a simple FastAPI To-Do API.

Requirements:

- Store tasks in a Python list.
- Each task should contain:
    - id
    - task_name

Implement:

- Get all tasks
- Add a task
- Delete a task

Use FastAPI and Pydantic.

Keep the implementation simple.
```

Bob analyzes the requirements and creates a task plan.

![Bob analyzing the requirements and creating a task plan](assets/image2.png)

## Step 3: Review and approve the plan

Bob presents the proposed actions in the **Tools awaiting approval** section.

Review the tasks and approve them. For example, Bob may propose:

- Creating the FastAPI application.
- Updating project files.
- Verifying the implementation.

Click **Approve to-do tools for task** to allow Bob to proceed.

This human-in-the-loop approach allows developers to remain responsible for design decisions while benefiting from AI assistance.

![Tools awaiting approval in Bob](assets/image3.png)

## Step 4: Review the generated application

Once the implementation is complete, review the generated code. The application consists of the following parts.

### Data model

A Pydantic model representing a task:

```python
class Todo(BaseModel):
    id: int
    task_name: str
```

### In-memory data store

Tasks are stored in a Python list:

```python
todos = [
    {"id": 1, "task_name": "Learn FastAPI"},
    {"id": 2, "task_name": "Explore IBM Bob"}
]
```

### API operations

The application provides:

- `GET /todos`
- `POST /todos`
- `DELETE /todos/{id}`

**Note:** Because large language models are probabilistic, generated code may differ slightly from the examples shown in this tutorial.

![Generated To-Do API code](assets/image4.png)

![Generated To-Do API code, continued](assets/image5.png)

## Step 5: Generate code using Literate Coding mode

Bob's Literate Coding mode enables us to generate code directly from natural language comments. Instead of writing the implementation manually, describe the functionality you want to create using a comment in the editor.

For example, enter the following comment in your Python file:

```python
# Create a Pydantic model named Task with id and task_name fields.
```

![Natural language comment in the editor](assets/image6.png)

Click **Generate**. Bob interprets the comment and generates the corresponding implementation. Review the generated code, and if it meets your requirements, click **Accept All** to apply the changes.

![Generating a Pydantic model from a natural language comment using Literate Coding mode](assets/image7.png)

## Step 6: Ask Bob to explain the code

Understanding generated code is an important part of AI pair programming. Ask Bob:

```text
Explain the generated To-Do API.
```

Bob can explain:

- Application architecture
- Data flow
- FastAPI components
- Pydantic models
- Endpoint behavior
- Design decisions

These explanations help developers understand how the application works rather than treating AI-generated code as a black box.

![Bob explaining the generated To-Do API](assets/image8.png)

## Step 7: Run and validate the application

Open a terminal and start the application:

```bash
uvicorn main:app --reload
```

Open:

```text
http://127.0.0.1:8000/docs
```

FastAPI automatically generates an OpenAPI specification and provides Swagger UI for testing the API.

Swagger UI allows developers to:

- Explore endpoints
- View request schemas
- Inspect responses
- Execute API calls directly from the browser

![Swagger UI for the To-Do API](assets/image9.png)

## Step 8: Validate the API

Use Swagger UI to validate the API behavior. Verify that the following operations work correctly.

### Retrieve tasks

```text
GET /todos
```

### Add a task

```text
POST /todos
```

Example request:

```json
{
  "id": 3,
  "task_name": "Build a To-Do API"
}
```

### Delete a task

```text
DELETE /todos/{id}
```

Testing generated APIs helps ensure that the implementation satisfies the original requirements.

![Validating the API in Swagger UI](assets/image10.png)

![API validation results in Swagger UI](assets/image11.png)

## Step 9: Generate unit tests

Ask Bob:

```text
Generate pytest unit tests for this application.
```

Bob generates an initial suite of tests that developers can review and refine.

Run the tests:

```bash
pytest
```

Reviewing and maintaining generated tests remains an important responsibility for developers.

![Bob generating pytest unit tests](assets/image12.png)

![pytest results](assets/image13.png)

## Step 10: Generate technical documentation

Ask Bob:

```text
Generate technical documentation for this To-Do API.
```

Bob can generate:

- Application overview
- Architecture description
- Endpoint summaries
- Request examples
- Response examples
- Usage instructions

This documentation complements FastAPI's automatically generated API documentation.

![Technical documentation generated by Bob](assets/image14.png)

## End-to-end AI pair programming workflow

This tutorial demonstrates how IBM Bob supports developers throughout the software development lifecycle. The workflow consists of:

1. Developers define requirements.
2. Bob creates an implementation plan.
3. Developers review and approve the plan.
4. Bob generates code.
5. Developers review the implementation.
6. Bob explains the generated solution.
7. Developers validate the application.
8. Bob generates tests.
9. Bob generates documentation.

Throughout the process, developers remain responsible for reviewing and validating AI-generated outputs.

Rather than replacing developers, AI pair programming augments human expertise and helps teams accelerate software delivery.

## Conclusion

In this tutorial, we used IBM Bob to build a simple To-Do API using FastAPI and an in-memory data store.

More importantly, we experienced how Bob functions as an AI pair programming assistant embedded directly into the developer workflow. From requirements analysis and implementation planning to code generation, testing, and documentation, Bob supports developers throughout the software development lifecycle.

AI pair programming combines automation with human expertise and enables developers to remain actively involved in reviewing, validating, and refining generated solutions.

This collaborative approach helps improve productivity, streamline engineering tasks, and enhance the overall software development experience.
