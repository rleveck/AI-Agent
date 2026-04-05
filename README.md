# AI Agent CLI

A CLI-based AI coding agent powered by Google’s Gemini API that can autonomously interact with a local codebase to solve programming tasks.

## 🚀 Overview

This project implements an autonomous agent that uses:
- Function calling
- System prompting
- An iterative agent loop

The agent analyzes problems, selects actions (e.g., reading files, executing code), and continuously refines its approach until a solution is reached.

## ✨ Features

- Read and analyze local files
- Execute Python code in a sandboxed environment
- Iterative reasoning loop for task completion
- Modular function-calling architecture

## 🛠️ Tech Stack

- Python
- Google Gemini API
- CLI interface

## ▶️ How It Works

1. User provides a task via CLI  
2. Agent analyzes the request using a system prompt  
3. Agent selects and executes tools (functions)  
4. Results are fed back into the loop  
5. Process repeats until completion  