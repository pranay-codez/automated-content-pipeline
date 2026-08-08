# Automated Content Pipeline

An n8n automation workflow that collects articles from an RSS feed, summarizes them using a locally hosted AI model with Ollama, and stores the results in a Notion database.

## Workflow

RSS Feed
↓
Edit Fields
↓
AI Agent
↓
Ollama AI Model
↓
Search Notion Database
↓
Check for Duplicate
↓
Create Notion Page

## Features

* Collects articles automatically from an RSS feed
* Extracts relevant article information
* Uses Ollama for local AI summarization
* Formats the generated summary
* Stores article summaries in a Notion database
* Stores article URL and author information
* Checks whether an article already exists before creating a new page
* Prevents duplicate Notion pages

## Technologies Used

* n8n
* Ollama
* Llama 3.2
* Notion
* RSS
* AI Agent

## Setup

### Requirements

* n8n
* Ollama
* Llama 3.2 or another compatible local model
* Notion account and integration
* RSS feed

### Workflow Setup

1. Import the `automated-content-pipeline.json` workflow into n8n.
2. Configure the RSS feed.
3. Connect your Notion credentials.
4. Give the Notion integration access to the target database.
5. Configure Ollama as the local chat model.
6. Select the required Ollama model.
7. Configure the Notion database properties.
8. Test the workflow with an RSS article.

## Duplicate Prevention

Before creating a Notion page, the workflow searches the Notion database using the article URL.

If the URL already exists:

```text
Article already exists
        ↓
Do not create another page
```

If the URL does not exist:

```text
New article
    ↓
Create Notion page
```

## What I Learned

This project helped me understand:

* No-code/low-code workflow automation
* Workflow design
* RSS feeds
* AI nodes in n8n
* Connecting local AI models with Ollama
* Notion API/database automation
* Conditional logic
* Duplicate detection
* Data mapping between workflow nodes
* Building an end-to-end automation system

## Project Status

Completed as part of my AI Automation learning roadmap.
