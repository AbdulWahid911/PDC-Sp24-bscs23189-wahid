# Step-by-Step Instructions to Run the Project

## Step 1 — Open the Project Folder

Open the folder containing:
- main.py
- test.py

Example folder name:

PDC-Sp24-23189-Wahid

---

## Step 2 — Open First Terminal

Inside the folder:

1. Click the folder address bar at the top
2. Type:

cmd

3. Press Enter

A terminal window will open inside the project folder.

---

## Step 3 — Install Required Packages

In the first terminal, run:

python -m pip install fastapi uvicorn httpx

Wait for installation to finish.

---

## Step 4 — Run the FastAPI Server

In the SAME first terminal, run:

python -m uvicorn main:app --reload

If successful, you will see:

Uvicorn running on http://127.0.0.1:8000

IMPORTANT:
Do NOT close this terminal.
The FastAPI server is now running.

---

## Step 5 — Open Second Terminal

Now open another terminal in the SAME project folder.

Again:
1. Click the folder address bar
2. Type:

cmd

3. Press Enter

A second terminal window will open.

---

## Step 6 — Run the Test Script

In the second terminal, run:

python test.py

This script sends multiple requests to the FastAPI server to simulate LLM failures and test the Circuit Breaker pattern.

---

## Step 7 — Expected Output

### First Requests
The first requests will timeout after 2 seconds:

Req 1 done in 2.00s | Status: 504
Req 2 done in 2.00s | Status: 504

This shows the external LLM API is failing.

---

### Circuit Breaker Opens

After repeated failures, the circuit breaker opens and future requests return immediately with a fallback response:

Req 3 done in 0.01s
Req 4 done in 0.01s

Response:

{
  "error": "Circuit Breaker OPEN",
  "fallback": "Here is a cached/default response so the app doesn't crash."
}

This proves the application remains responsive even when the AI service fails.