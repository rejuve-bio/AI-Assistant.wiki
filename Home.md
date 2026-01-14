## Title: AI Assistant – Architecture Overview
# Content:

The AI Assistant Backend powers natural-language querying over biological knowledge graphs.

At a high level, the system:
1. Accepts a natural language question
2. Converts it into a structured anotating format graph request
3. Retrieves data from graph and vector stores
4. Synthesizes a grounded response using LLMs

This Wiki documents the internal architecture, request formats, and design contracts.
