# Gemini Context Window Chatbot

## Project Overview
This project is a conversational AI chatbot developed using Python and the Google Gemini API in Google Colab. It maintains recent conversation history to answer follow-up questions using previous messages.

## Features
- Conversational chatbot using Gemini API.
- Context history management.
- Stores user and assistant messages.
- Maintains the latest 10 messages.
- Uses previous conversation details for follow-up questions.
- Basic error handling.

## Technologies Used
- Python
- Google Colab
- Google Gemini API
- google-genai SDK

## How It Works
1. The user enters a message.
2. The chatbot stores the message in conversation history.
3. It keeps the latest 10 messages.
4. Previous messages are included in the prompt.
5. Gemini generates a response.
6. The assistant response is stored in conversation history.

## Configuration
The Gemini API key is accessed securely using Google Colab Secrets.

Secret name: `GEMINI_API_KEY`

## Run the Project
1. Open `colab.ipynb` in Google Colab.
2. Install the required Gemini SDK.
3. Configure the Gemini API key in Colab Secrets.
4. Initialize the Gemini client.
5. Run the chatbot cells.
6. Start asking questions.

## Project Purpose
Developed as part of a Generative AI internship to understand LLM integration, prompt construction and context window management.
