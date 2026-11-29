# TravelMate AI – AI-Powered Travel Assistant Chatbot

A web-based, AI-powered chatbot designed to assist travellers with travel information, transportation enquiries, currency conversion, expense tracking and travel budget planning.

## 1. Project Overview

The Travel Budget Management Chatbot is a web-based application developed to help users access travel information and manage their travel expenses through natural-language conversations.

The chatbot provides a single platform where users can:
- Retrieve transportation routes, schedules and service-status information.
- Convert currencies using an external exchange-rate API.
- Understand Gen Z slang used in online conversations.
- Ask general travel-related questions.
- Record and track travel expenses.
- Plan travel budgets and monitor their spending.

The system integrates custom CSV datasets, the Frankfurter API, Google Gemini and an SQLite database to support its functions.

## 2. Problem Statement

Travellers may experience difficulties when searching for travel information and managing their travel expenses. These challenges include:

- Finding suitable transportation routes between destinations.
- Obtaining transportation schedules and service-status information.
- Understanding currency exchange rates when travelling overseas.
- Getting relevant answers to general travel questions.
- Understanding unfamiliar Gen Z slang used in online conversations.
- Planning and monitoring travel expenses within a budget.

The chatbot aims to provide a convenient platform for accessing travel information and managing travel budgets through natural-language interaction.

## 3. Project Objectives

1. To develop a web-based chatbot for travel-related enquiries.
2. To retrieve transportation information using custom CSV datasets.
3. To integrate an external API for currency conversion.
4. To provide natural and conversational responses using Google Gemini.
5. To explain Gen Z slang using a custom dataset.
6. To support travel expense tracking and budget planning using SQLite.

## 4. Main Functions

### 4.1 Travel Information Retrieval

Retrieves relevant information from the custom travel dataset to answer transportation-related questions, including routes, schedules and service-status enquiries.

### 4.2 Currency Conversion

Converts currencies using exchange-rate information retrieved from the Frankfurter API.

### 4.3 Gen Z Slang Explanation

Identifies slang keywords from the custom slang dataset and provides their meanings. Gemini can also assist when a slang term is not available in the dataset.

### 4.4 General Travel Assistance

Uses Google Gemini to answer general travel questions and provide travel-related suggestions.

### 4.5 Expense Tracking

Allows logged-in users to record and retrieve their travel expenses. The system stores expense information in SQLite and provides expense summaries.

### 4.6 Travel Budget Planning and Monitoring

Allows logged-in users to set a travel budget by providing their budget amount, destination, travel duration and number of travellers.

The chatbot generates suggested budget allocations across categories such as:
- Flights and long-distance transportation
- Accommodation
- Food and drinks
- Local transportation
- Activities and attractions
- Emergency fund

Users can also monitor their total expenses, remaining budget and budget usage.

**Note:** Budget allocation is based on predefined percentages and does not use live flight or accommodation prices.

## 5. Team Members

| Name | GitHub Profile | Role |
|---|---|---|
| NUR IRDINA BATRISYA BINTI ZULHAZMI | [irdinazlhzm](https://github.com/irdinazlhzm) | Project Leader |
| NUR EMALLYN SOFEA BINTI NORIZAL | [emallynsofea](https://github.com/emallynsofea) | Backend Developer |
| NURBATUL ZAYNAB BINTI DARUL AZAHAR | [batulazahar](https://github.com/batulazahar) | Frontend Developer / Model Integrator |
| TIJANIE MARSYA BINTI ROSLIM | [janieroslim1230](https://github.com/janieroslim1230) | Frontend Developer / Domain Specialist |

## 6. Domain and Datasets

**Selected Domain:** Travel and Tourism

The project uses custom CSV datasets to support travel information retrieval and Gen Z slang explanations.

| Dataset | Records | Description |
|---|---:|---|
| `travel_dataset_verified.csv` | 497 | Contains travel questions, intent labels, entities and corresponding responses. |
| `genz_slang.csv` | 145 | Contains Gen Z slang keywords and their descriptions. |

**Travel dataset columns:**
- `query`
- `intent`
- `entities`
- `response`

**Gen Z slang dataset columns:**
- `keyword`
- `description`

The datasets are stored in the `data/` directory and loaded using `src/data_loader.py`.

## 7. System Architecture

The system follows a client-server architecture that integrates a web interface, Flask backend, data retrieval, external services, AI processing and database management.

### System Workflow

1. The user submits a question through the chatbot web interface.
2. Flask receives the request through the `/chat` endpoint.
3. The chatbot processes the question and identifies the relevant intent.
4. The system directs the request to the appropriate function:
   - Travel and slang dataset retrieval.
   - Currency conversion through the Frankfurter API.
   - Expense tracking using SQLite.
   - Travel budget planning and monitoring using SQLite.
   - General travel assistance using Gemini.
5. The chatbot prepares the response.
6. Flask returns the response to the frontend for display.

## 8. Technologies and Model

| Component | Technology | Purpose |
|---|---|---|
| Programming Language | Python | Backend development and chatbot logic |
| Frontend | HTML, CSS, JavaScript | Chatbot user interface |
| Backend Framework | Flask | Handles web requests and chatbot communication |
| Authentication | Google OAuth | User authentication |
| AI Model | Google Gemini | Generates AI-powered responses |
| AI Integration | Google GenAI SDK | Connects the application to Gemini |
| Data Processing | Pandas | Loads and processes CSV datasets |
| Currency API | Frankfurter API | Retrieves currency exchange rates |
| Database | SQLite | Stores user expenses and travel budgets |

### Model Integration

The project integrates Google's Gemini model using the `google-genai` Python package.

**Model:** `gemini-3.5-flash-lite`

**Integration method:** The chatbot sends prompts to the Gemini API using the Google GenAI SDK and processes the generated responses.

The Gemini API key is stored in an environment variable named `GEMINI_API_KEY` to avoid exposing sensitive credentials in the source code.

## 9. Project Structure

```text
CSC649-Group-Project/
│
├── app/
│   ├── static/
│   │   ├── css/
│   │   │   └── style.css
│   │   └── js/
│   │       └── script.js
│   ├── templates/
│   │   └── index.html
│   └── README.md
│
├── data/
│   ├── travel_dataset_verified.csv
│   ├── genz_slang.csv
│   ├── TransitChat-Conversational_Route_and_Schedule_Dataset (1).csv
│   └── README.md
│
├── docs/
│   └── README.md
│
├── src/
│   ├── chatbot.py
│   ├── currency_converter.py
│   ├── data_loader.py
│   ├── expense_tracker.py
│   ├── budget_monitoring.py
│   └── README.md
│
├── tests/
│   ├── test_chatbot_performance.py
│   └── README.md
│
├── .env.example
├── .gitignore
├── requirements.txt
├── web_app.py
├── test_cases.md
├── test_chatbot_e2e.py
├── test_chatbot_stage5.py
├── test_gemini.py
└── README.md
```

## 10. Installation and How to Run

### Prerequisites

- Python 3.10 or later
- Git
- Google Gemini API key
- Google OAuth credentials

### Step 1: Clone the Repository

```bash
git clone <repository-url>
cd CSC649-Group-Project
```

### Step 2: Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure Environment Variables

Create a `.env` file in the project root directory and configure the required credentials.

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

Add the Google OAuth configuration required by the application according to the project's setup.

**Important:** Do not upload or commit the `.env` file to GitHub.

### Step 5: Run the Application

```bash
python web_app.py
```

### Step 6: Open the Chatbot

Open your browser and navigate to:

```text
http://127.0.0.1:5000
```

The chatbot interface should now be available.

## 11. Testing

The project includes system testing and chatbot response-time performance testing.

### System Testing

The `test_cases.md` file documents eight system test cases covering:

- Travel information retrieval
- Reverse travel directions
- Gen Z slang detection
- Response relevance
- Empty input handling
- Frontend functionality
- Backend integration

Additional testing should cover expense tracking, travel budget planning and budget monitoring.

### Performance Testing

The `tests/test_chatbot_performance.py` script evaluates chatbot response time across five categories:

- Travel Route
- Travel Status
- Currency Conversion
- Gen Z Slang
- General Travel

Each category is tested five times. The script calculates the average, minimum and maximum response time and exports the results to `performance_results.csv`.

To run the performance test:

```bash
python -m tests.test_chatbot_performance
```

## 12. Challenges and Limitations

- Travel information retrieval depends on the coverage and accuracy of the available CSV dataset.
- The chatbot may not find matching information for every transportation enquiry.
- Currency conversion depends on the availability of the Frankfurter API.
- Gemini-generated responses may occasionally contain inaccurate or incomplete information.
- Travel budget allocation uses predefined percentages instead of actual flight and accommodation prices.
- SQLite may have limitations when handling a large number of simultaneous users.

## 13. Future Enhancements

- Expand the travel dataset with more destinations and transportation information.
- Integrate real-time transportation APIs for updated schedules and service information.
- Improve intent recognition for more complex user questions.
- Enhance AI response accuracy through better data retrieval and validation.
- Provide personalised budget recommendations using actual travel prices.
- Upgrade the database to support larger numbers of users.

## 14. Generative AI (GenAI) Usage

Generative AI is integrated into the project through Google's Gemini API to support natural-language response generation and general travel enquiries.

GenAI tools may also be used during development to assist with:
- Code suggestions and debugging.
- Prompt improvements.
- Documentation preparation.

All AI-assisted outputs are reviewed, modified where necessary and tested by the project team.

## Demo
https://drive.google.com/file/d/1Ukzs8o8-thfnajhs5o4wGtbnlEqWi15K/view?usp=sharing 
