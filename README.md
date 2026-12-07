
# Gemini AI Chatbot

A simple AI chatbot built with Python using Google's Gemini API.

The chatbot takes messages from the user and generates responses using Gemini. It also maintains conversation history, so previous messages can be used as context for future replies.

## Features

- AI-powered responses using Gemini API
- Maintains conversation history
- Uses system instructions to guide responses
- Handles API errors and connection issues
- Includes request timeout handling
- Secure API key input using getpass

## Technologies Used

- Python
- Google Gemini API
- Requests

## Requirements

- Python 3.9+
- Requests library
- Gemini API key

## Installation

Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
```

Move into the project folder:

```bash
cd YOUR_REPOSITORY_NAME
```

Install the required library:

```bash
pip install requests
```

## API Key Setup

Get an API key from Google AI Studio.

The program will ask for your API key when you run it. The key is entered using `getpass`, so it won't be displayed while typing.

## Run the Project

```bash
python chatbot.py
```

Start chatting with the bot. Type `exit` to close it.

## Note

An active internet connection and a valid Gemini API key are required to use the chatbot.

## Author

Taki Hasan
