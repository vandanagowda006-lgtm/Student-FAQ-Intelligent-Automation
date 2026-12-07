# Student FAQ Intelligent Automation

## Project Overview
Student FAQ Intelligent Automation is an AI-powered workflow developed using **n8n** and **Ollama**. It automates responses to student queries using a locally running Large Language Model (LLM).

The workflow receives questions through a webhook, validates the input, sends valid questions to the AI model, and returns an appropriate response.

## Technologies Used
- **n8n** – Workflow automation platform
- **Ollama** – Local AI model execution
- **Llama 3.2** – Large Language Model
- **JavaScript** – Data processing and validation
- **Webhook** – Receives student questions

## Workflow Process
1. **Webhook Trigger:** Receives student questions through an HTTP POST request.
2. **Input Validation:** Checks whether the student has submitted a valid question.
3. **AI Processing:** Sends valid questions to the Ollama Llama 3.2 model.
4. **Response Processing:** Extracts and processes the AI-generated answer.
5. **Conditional Handling:** Checks whether a usable response was generated.
6. **Response Delivery:** Returns the AI-generated answer or an escalation message.
7. **Invalid Input Handling:** Returns an error message when the question is empty or invalid.

## Key Features
- Automated student FAQ responses.
- AI-powered natural language processing.
- Input validation.
- Conditional workflow execution.
- Invalid-question handling.
- Local AI processing using Ollama.

## How to Run
1. Install Node.js and n8n.
2. Install Ollama.
3. Download the Llama 3.2 model using:
   `ollama pull llama3.2`
4. Start Ollama and n8n.
5. Import the workflow JSON file into n8n.
6. Activate or publish the workflow.
7. Send student questions to the configured webhook using an HTTP POST request.

## Example Request
```json
{
  "question": "What is the attendance requirement for students?"
}
```

## Example Response
```json
{
  "status": "success",
  "question": "What is the attendance requirement for students?",
  "answer": "The attendance requirement for students varies depending on the institution..."
}
```

## Project Objective
The objective of this project is to demonstrate intelligent workflow automation by integrating n8n with a locally hosted AI model to handle student queries efficiently.

---
**Project:** Student FAQ Intelligent Automation  
**Category:** Intelligent Workflow Automation  
**Built With:** n8n, Ollama and Llama 3.2
