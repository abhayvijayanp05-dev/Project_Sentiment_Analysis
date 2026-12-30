# Sentiment Analysis Web Application

A Python-based Natural Language Processing (NLP) application that analyzes text and identifies its sentiment using IBM Watson's Sentiment BERT service.

The project combines a Flask backend, a lightweight web interface, and an external NLP service to demonstrate sentiment classification, API integration, Python package organization, and unit testing.

**Project Status:** In Development

---

## Table of Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [Installation](#installation)
- [Running the Application](#running-the-application)
- [Sentiment Analysis Module](#sentiment-analysis-module)
- [Testing](#testing)
- [API Integration](#api-integration)
- [Current Limitations](#current-limitations)
- [Security Considerations](#security-considerations)
- [Screenshots](#screenshots)
- [Future Improvements](#future-improvements)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

---

## Overview

Sentiment Analysis is an NLP application designed to identify the emotional polarity of text.

It integrates IBM Watson's Sentiment BERT service to classify submitted text into three sentiment categories:

- Positive
- Negative
- Neutral

The application uses Flask to serve a web interface and Python modules to communicate with the external sentiment analysis service.

This project was developed as part of an applied learning exercise involving Flask development, external API integration, Python testing, and software organization.

## Problem Statement

Understanding the sentiment expressed in written text is useful for analyzing customer feedback, reviews, and other forms of textual communication.

Manually examining large amounts of text can be time-consuming.

This project demonstrates an automated approach using an NLP service to classify text and return a sentiment label with an associated score.

## Key Features

| Feature | Description |
|---|---|
| Text Input | Accepts user-provided text through a web interface. |
| Sentiment Classification | Identifies positive, negative, and neutral sentiment. |
| IBM Watson Integration | Uses an external Sentiment BERT NLP service. |
| Confidence Score | Extracts the sentiment score returned by the service. |
| Flask Backend | Provides the application server and HTML rendering. |
| Modular Python Package | Separates sentiment analysis functionality from the server. |
| Unit Testing | Includes tests for the three sentiment categories. |

## Technology Stack

### Backend
- Python
- Flask
- Requests

### Frontend
- HTML5
- JavaScript
- Bootstrap 4

### Natural Language Processing
- IBM Watson Sentiment BERT
- Natural Language Processing (NLP)

### Testing
- Python unittest

### Development Tools
- Git
- GitHub
- Visual Studio Code

## System Architecture

The application follows a simple client-server architecture.

```mermaid
flowchart TD
    A[User] --> B[HTML Interface]
    B --> C[JavaScript]
    C --> D[Flask Server]
    D --> E[Sentiment Analysis Module]
    E --> F[IBM Watson Sentiment BERT API]
    F --> E
    E --> D
    D --> C
    C --> B
    B --> A
```

The diagram represents the intended end-to-end workflow. The frontend-to-analysis Flask endpoint is not yet connected in the current repository version.

## Project Structure

```text
Project_Sentiment_Analysis/
│
├── SentimentAnalysis/
│   ├── __init__.py
│   └── sentiment_analysis.py
│
├── static/
│   └── mywebscript.js
│
├── templates/
│   └── index.html
│
├── server.py
├── test_sentiment_analysis.py
├── README.md
├── LICENSE
└── .gitignore
```

### Important Files

| File | Responsibility |
|---|---|
| server.py | Flask application and request handling logic. |
| sentiment_analysis.py | Communicates with IBM Watson and extracts sentiment results. |
| __init__.py | Initializes the SentimentAnalysis Python package. |
| index.html | Provides the user interface. |
| mywebscript.js | Handles frontend interactions and asynchronous requests. |
| test_sentiment_analysis.py | Contains sentiment classification tests. |

## How It Works

The sentiment analysis module follows these steps:

1. Receives the input text.
2. Constructs a JSON payload.
3. Sends a POST request to the IBM Watson Sentiment BERT service.
4. Extracts the sentiment label and score.
5. Returns the result as a Python dictionary.

Example response structure:

```python
{
    "label": "SENT_POSITIVE",
    "score": 0.95
}
```

The score above is an illustrative example, not a measured result from this repository.

## Installation

### Prerequisites

- Python 3.9 or later recommended.
- pip package manager.
- Git.
- Internet connectivity for the external IBM Watson service.

### 1. Clone the Repository

```bash
git clone https://github.com/abhayvijayanp05-dev/Project_Sentiment_Analysis.git

cd Project_Sentiment_Analysis
```

### 2. Create a Virtual Environment

Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

Linux/macOS:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

The current source imports Flask and Requests.

```bash
pip install flask requests
```

A pinned dependency manifest is not currently included in the repository.

## Running the Application

Start the Flask development server:

```bash
python server.py
```

The application is configured to run on:

```text
http://127.0.0.1:5000
```

**Current limitation:** The home page is registered, but the JavaScript sentiment submission endpoint is not registered in the current Flask server. Consequently, the complete browser-based analysis workflow requires additional implementation.

The sentiment analysis module and its tests can be exercised independently, subject to external service availability.

## Sentiment Analysis Module

The core functionality is implemented in:

```text
SentimentAnalysis/sentiment_analysis.py
```

Example usage:

```python
from SentimentAnalysis.sentiment_analysis import sentiment_analyzer

result = sentiment_analyzer("I love working with Python")

print(result)
```

Expected response structure:

```python
{
    "label": "SENT_POSITIVE",
    "score": 0.95
}
```

The output above illustrates the response format; actual labels and scores depend on the external service.

## Testing

The project includes unit tests implemented using Python's built-in `unittest` framework.

Test cases cover:

- Positive sentiment.
- Negative sentiment.
- Neutral sentiment.

Run the tests from the project root:

```bash
python -m unittest test_sentiment_analysis.py -v
```

**Note:** These tests currently call the external IBM Watson service. Internet connectivity and service availability are required. They are not isolated unit tests with mocked dependencies.

## API Integration

The sentiment analysis module communicates with the IBM Watson Sentiment BERT service.

**Service endpoint:**

```text
https://sn-watson-sentiment-bert.labs.skills.network/v1/watson.runtime.nlp.v1/NlpService/SentimentPredict
```

**HTTP method:** POST

**Request payload:**

```json
{
    "raw_document": {
        "text": "I love working with Python"
    }
}
```

**Required model header:**

```text
grpc-metadata-mm-model-id:
sentiment_aggregated-bert-workflow_lang_multi_stock
```

The service response contains the document sentiment label and score.

The current integration does not include authentication configuration in the repository. Availability of the hosted learning service is not guaranteed.

## Current Limitations

The following limitations have been identified in the current implementation:

- The Flask sentiment submission endpoint is not registered.
- The Flask server contains a duplicate home route decorator.
- No dependency lockfile or requirements manifest is included.
- External HTTP requests do not specify a timeout.
- Network exceptions are not comprehensively handled.
- Automated tests depend on an external service.
- Frontend input and error validation need improvement.
- No deployment configuration is included.

These are known development gaps, not completed features.

## Security Considerations

- Do not commit API keys, credentials, or private configuration files.
- Validate and sanitize user-submitted text.
- Implement request timeouts and appropriate error handling.
- Avoid exposing Flask development servers directly to public networks.
- Use a production WSGI server for deployment.
- Keep external service configuration separate from application source code.

## Screenshots

Screenshots will be added after the browser-based application workflow is fully connected and verified.

Suggested screenshots:

| Screenshot | Description |
|---|---|
| Application Interface | Main sentiment analysis interface. |
| Positive Result | Example positive sentiment output. |
| Negative Result | Example negative sentiment output. |
| Neutral Result | Example neutral sentiment output. |

## Future Improvements

The following improvements are planned:

- Complete Flask endpoint integration.
- Improve frontend input validation.
- Add structured exception handling.
- Introduce request timeouts.
- Add isolated unit tests using mocking.
- Create a requirements.txt dependency manifest.
- Improve frontend responsiveness and accessibility.
- Add automated testing through GitHub Actions.
- Prepare production deployment configuration.

## Contributing

Contributions and suggestions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Run the available tests.
5. Submit a pull request with a clear description.

## License

This project includes the Apache License 2.0.

See the [LICENSE](LICENSE) file for the complete terms.

The repository retains the original IBM Developer Skills Network copyright and attribution notices.

## Author

**Abhay Vijayan P**

BSc Computer Science Graduate | Software Development | Python | AI & Machine Learning

- GitHub: [abhayvijayanp05-dev](https://github.com/abhayvijayanp05-dev)
- LinkedIn: [Abhay Vijayan](https://linkedin.com/in/abhay-vijayan-p-a712603a7)

---

*Developed as part of an applied learning project exploring Python, Flask, and Natural Language Processing.*
