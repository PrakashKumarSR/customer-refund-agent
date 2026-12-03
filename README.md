# CampusX Customer Refund Agent

An AI-powered customer refund assistant built using **Google Agent Development Kit (ADK), Gemini and SQLite**. The agent helps CampusX students identify their enrollments, understand refund policies, check refund eligibility, submit refund requests and track their refund status through natural-language conversations.

This project demonstrates how an AI agent can interact with database-backed tools to perform structured business workflows while following predefined rules and requiring user confirmation before submitting a refund request.

## 1. Project Overview

The CampusX Customer Refund Agent automates the refund assistance process using an AI-powered conversational interface.

Instead of manually checking student details, course purchases and refund policies, users can interact with the agent in natural language.

The agent identifies students using their registered email address and retrieves enrollment information from an SQLite database. Based on the configured refund policy, it determines eligibility and guides students through the refund request process.

**Important:** This is a demonstration project using sample student and enrollment data. It does not process real payments or transfer money.

## 2. Key Features

- **Student Identification:** Identifies students using their registered email address.
- **Enrollment Retrieval:** Fetches the student's enrolled courses and purchase information.
- **Refund Policy Assistance:** Explains the configured refund policy.
- **Eligibility Checking:** Evaluates refund eligibility using purchase date, course completion percentage and enrollment status.
- **Refund Amount Calculation:** Determines the full actual amount paid for an eligible enrollment.
- **Refund Request Submission:** Collects a refund reason and requests explicit confirmation before saving the request.
- **Refund Status Tracking:** Retrieves the latest refund status from the database.
- **Conversation State Management:** Remembers the selected student during the conversation.
- **Database Integration:** Uses SQLite to store and retrieve student, course and enrollment information.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application development and backend logic |
| Google ADK | AI agent development and tool orchestration |
| Gemini | Large Language Model (LLM) |
| SQLite | Database management |
| SQL | Data retrieval and database operations |
| Python Regex | Email format validation |

## 4. Refund Eligibility Rules

The agent follows a predefined refund policy.

| Condition | Requirement |
|---|---|
| Refund Window | Within 7 days of purchase |
| Course Completion | Maximum 20% |
| Enrollment Status | Must be active |
| Refund Amount | Full actual amount paid |
| Refund Reason | Required |
| User Confirmation | Required before submission |

**Eligibility conditions:**

- The purchase must be within the 7-day refund window.
- Course completion must not exceed 20%.
- The enrollment must have an active status.
- The refund reason is mandatory but does not affect eligibility.

The 7-day and 20% boundaries are inclusive.

If any eligibility condition fails, the agent explains the reason and does not submit the refund request.

## 5. Agent Workflow

The agent follows a structured workflow to handle refund-related queries.

1. **Student Identification:** Requests the registered email address and identifies the student from the database.
2. **Enrollment Retrieval:** Fetches all enrollments associated with the selected student.
3. **Course Selection:** Identifies the relevant enrollment. If multiple courses match, the agent asks the student to clarify.
4. **Eligibility Verification:** Checks the purchase date, completion percentage and enrollment status.
5. **Refund Calculation:** Retrieves the actual amount paid for an eligible enrollment.
6. **Reason Collection:** Requests a refund reason if one has not already been provided.
7. **Confirmation:** Presents a confirmation request before saving the refund request.
8. **Request Submission:** Updates the enrollment status to `refund_requested` after confirmation.
9. **Status Tracking:** Allows the student to check the current refund status.

### Refund Statuses

| Status | Meaning |
|---|---|
| active | Enrollment is active and no refund request has been submitted |
| refund_requested | Refund request has been saved and is pending processing |
| refunded | Simulated refund has been completed |

The demo does not automatically process refunds or promise a processing time.

## 6. Project Structure

```text
customer-refund-agent/
│
├── refund_agent/
│   ├── __init__.py
│   ├── agent.py
│   ├── tools.py
│   ├── setup_database.py
│   └── campusx.db
│
├── .env
├── .gitignore
├── requirements.txt
└── README.md
```

**File descriptions:**

- `agent.py` – Defines the root AI agent, Gemini model, instructions and available tools.
- `tools.py` – Implements database operations, student identification, refund eligibility checks, refund requests and status tracking.
- `setup_database.py` – Creates the SQLite database and inserts sample students, courses and enrollment records.
- `campusx.db` – SQLite database generated by the setup script.
- `requirements.txt` – Contains the Python dependencies.
- `.env` – Stores the Gemini API key locally. Do not upload this file to GitHub.
- `__init__.py` – Makes the agent directory a Python package.

**Note:** Keep `setup_database.py` in the same directory as `tools.py` so both scripts access the same `campusx.db` file.

## 7. Database Design

The application uses SQLite with three relational tables.

### Students

Stores student identification information.

- student_id
- name
- email

### Courses

Stores course information.

- course_id
- course_name
- price

### Enrollments

Stores student course enrollment and refund information.

- enrollment_id
- student_id
- course_id
- purchased_at
- amount_paid
- completion_percent
- status
- refund_reason

**Sample database records:**
- 5 sample students
- 3 sample courses
- 10 sample enrollments

The database uses primary keys, foreign keys, constraints and transactions to maintain data consistency.

## 8. Installation and Setup

### Prerequisites

- Python 3.10 or later (compatible with your installed Google ADK version).
- Google AI Studio API key.
- GitHub account (for accessing the source code).

### Step 1: Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/customer-refund-agent.git
```

Navigate to the project directory:

```bash
cd customer-refund-agent
```

### Step 2: Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### Step 3: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure the Gemini API key

Create a `.env` file or configure the environment variable.

Windows PowerShell:

```powershell
$env:GOOGLE_API_KEY="YOUR_GEMINI_API_KEY"
```

Replace the placeholder with your actual API key.

Never commit your API key to GitHub.

### Step 5: Create the database

Run:

```bash
python refund_agent/setup_database.py
```

This creates `campusx.db` with sample student, course and enrollment records.

The database setup script intentionally stops if the database already exists to prevent accidental overwriting.

### Step 6: Run the AI agent

From the project root directory:

```bash
adk run refund_agent
```

Alternatively, launch the ADK web interface:

```bash
adk web
```

Select the `refund_agent` application in the interface to interact with the agent.

## 9. Available Agent Tools

The agent uses six custom Python tools:

| Tool | Functionality |
|---|---|
| `get_refund_policy` | Retrieves the common refund policy |
| `identify_student` | Identifies a student using their email |
| `get_my_enrollments` | Retrieves the selected student's enrollments |
| `check_refund_eligibility` | Evaluates refund eligibility |
| `request_refund` | Submits a refund request after confirmation |
| `get_refund_status` | Retrieves the current refund status |

These tools allow the Gemini-powered agent to interact with the SQLite database and execute the refund workflow using structured operations.

## 10. Example User Interactions

**Student Identification**

User: I want to request a refund for my course.

Agent: Please share the email address you used to purchase your CampusX course.

**Enrollment Retrieval**

Agent: I found your enrollments. Which course would you like to request a refund for?

**Eligibility Checking**

Agent: Your enrollment is eligible for a refund based on the purchase date and course completion percentage.

**Refund Confirmation**

Agent: Your eligible refund amount is INR 1,499. Would you like to submit the refund request?

**Request Submission**

Agent: Your demo refund request has been saved successfully. Your request is pending processing.

## 11. Security and Limitations

- Uses sample student records rather than real customer information.
- Email lookup identifies a demo database record; it does not verify account ownership.
- API keys and credentials should be kept outside the repository.
- Refund eligibility is determined by predefined business rules.
- Refund submission requires explicit user confirmation.
- The application saves refund requests in SQLite; it does not integrate with a real payment gateway.
- The demo does not perform automatic refund processing.

## 12. Future Enhancements

- Develop a web-based frontend for student interactions.
- Integrate a production database.
- Add authentication and authorization.
- Implement an administrative dashboard for refund management.
- Integrate payment gateway APIs for actual refund processing.
- Add monitoring, logging and improved error handling.
- Deploy the application to a cloud hosting platform.

## 13. Author

**Prakash Kumar S R**

Computer Science and Engineering

GitHub: https://github.com/YOUR_USERNAME

---

*Built as a practical demonstration of AI agents, tool calling, database integration and automated business workflows using Google ADK.*
