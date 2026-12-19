# Vacation Assistant (MCP Agent)

An AI agent for a fictional company, **Nile Horizon Travel**, that handles employee leave requests using tools exposed through MCP (Model Context Protocol).

## The problem

Leave requests go back and forth between employees, HR, and managers.

## What it does

- Employees chat with the assistant about their leave
- The agent checks balance, books leave, and cancels leave through MCP tools
- Can check the weather for the requested dates
- Manager approval is handled by a separate approval workflow

## About this repository

This folder contains the **AI Agent workflow only**. The full system has 9 workflows: the agent, the tool workflows (search, book, cancel, weather), two MCP servers, and an approval handler. The tool and MCP-server workflows are not included here.

The system also uses n8n Data Tables, which are not exported with the JSON.

## Project origin

Built as a training assignment and reviewed by the instructor. I adapted it by using OpenRouter instead of Ollama and adjusting the weather rules.

## Requirements

- n8n with MCP Client/Server nodes
- OpenRouter or OpenAI key
- The related tool workflows and MCP servers (not included)

## Notes

The MCP endpoints depend on where n8n runs. Update them to match your own instance.
