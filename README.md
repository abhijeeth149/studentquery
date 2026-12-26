# StudentQuery
# AI-Powered Student Query Assistant Using n8n

## Project information

- **Project:** AI-Powered Student Query Assistant
- **Platform:** n8n
- **AI Model:** Google Gemini
- **Database:** Google Sheets
- **Testing Tool:** Postman
- **Difficulty:** Beginner
- **Duration:** 3 Hours

## 1. Project objective

Build an AI-powered assistant that accepts questions from students, generates answers using Google Gemini, and automatically stores the questions and answers in Google Sheets.

The workflow should also return the generated answer to the person who submitted the question.

### What will we build?

When a student submits a question:

1. n8n receives the question through a Webhook.
2. Google Gemini understands the question and generates an answer.
3. Google Sheets stores the student details, question and answer.
4. n8n returns the answer to the student through the Webhook response.

**Important:** The same Production URL should accept multiple requests without manually restarting the workflow each time.

## 2. Tools required

Before starting, make sure you have access to:

- n8n account: https://n8n.io/
- Google account: https://accounts.google.com/
- Google Gemini API: https://aistudio.google.com/
- Postman: https://www.postman.com/

You can use an existing Gemini credential in n8n or configure your own API credential.

## 3. Understand the workflow

The final workflow will look like this:

Webhook → Basic LLM Chain → Google Sheets → Respond to Webhook

Google Gemini Chat Model will be connected to the Model input of Basic LLM Chain.

**Purpose of each node:**

| Node | Purpose |
| --- | --- |
| Webhook | Receives student questions |
| Basic LLM Chain | Processes the question and generates an answer |
| Google Gemini Chat Model | Provides AI capabilities |
| Google Sheets | Saves student information and answers |
| Respond to Webhook | Sends the generated answer back |

---

## 4. Step-by-step implementation

### Step 1: Create a new workflow

1. Log in to your n8n account.
2. Open the Workflows section.
3. Click on Create Workflow or New Workflow.
4. Rename the workflow to:

`AI Student Query Assistant`

You will now see a blank workflow canvas.

### Step 2: Add the Webhook node

1. Click the + button on the workflow canvas.
2. Search for Webhook.
3. Select the Webhook node.
4. Configure the following settings:

| Setting | Value |
| --- | --- |
| HTTP Method | POST |
| Path | student-query |
| Respond | Using Respond to Webhook Node |
1. Save the configuration.

The Webhook will act as the entry point for our application.

### Step 3: Understand Test URL and Production URL

The Webhook provides two URLs.

**Test URL**

- Used while developing and testing the workflow.
- Usually requires the workflow to be listening for a test request.
- Not intended for continuous production use.

**Production URL**

- Used after publishing the workflow.
- Automatically triggers a new execution for every incoming request.
- Does not require manually clicking Execute Workflow for every request.

For initial testing, use the Test URL. After the workflow is complete, publish it and use the Production URL.

Keep the Production URL safe.

### Step 4: Prepare the test data

Open Postman.

1. Create a new HTTP request.
2. Select POST as the method.
3. Paste your Webhook Test URL.
4. Select Body.
5. Select raw.
6. Choose JSON.

Paste the following sample:

```
{
  "studentName": "Rahul",
  "question": "What is inheritance in Python?"
}
```

Keep this request ready for testing.

### Step 5: Add the Basic LLM Chain node

1. Return to the n8n workflow.
2. Click the + button.
3. Search for Basic LLM Chain.
4. Select the node.
5. Connect the Webhook output to the Basic LLM Chain input.

This node will process the question received from the student.

### Step 6: Configure the AI prompt

Inside Basic LLM Chain:

1. Open Parameters.
2. Find Chat Messages.
3. Add a System prompt.
4. Set the prompt type to System.
5. Select Expression mode in the message field.

Paste the following prompt:

```
You are a friendly technical tutor helping students prepare for software developer placement interviews.

A student has submitted the following question:

{{ $json.body.question }}

Your task:

1. Explain the concept in simple English.
2. Provide a practical real-world example.
3. If the question is programming-related, provide a simple code example.
4. Explain the code briefly.
5. Include one commonly asked interview question related to this topic.

Keep the response structured, accurate and beginner-friendly.
```

This prompt instructs the AI to explain technical concepts in a student-friendly way.

### Step 7: Add Google Gemini Chat Model

1. Click the Model connection below the Basic LLM Chain node.
2. Search for Google Gemini Chat Model.
3. Select it.
4. Choose an available Gemini model.
5. Configure your Google Gemini credentials.

If you do not have credentials:

1. Open Google AI Studio.
2. Sign in with your Google account.
3. Create an API key.
4. Return to n8n.
5. Open the Google Gemini credential setup.
6. Enter the API key and save it.

Do not share your API key with anyone or paste it into Postman.

Connect the Google Gemini Chat Model to the Model input of Basic LLM Chain.

**Note:** The Gemini node is a model sub-node. It connects to the Model input, not to the normal workflow sequence.

### Step 8: Test the AI response

1. Open Postman.
2. Send the sample request.
3. Return to n8n.
4. Check the Basic LLM Chain execution output.

You should see an AI-generated explanation of Python inheritance.

In the output, the generated answer is available in the `text` field.

Do not continue until the AI node generates an answer successfully.

---

## 5. Save student information in Google Sheets

### Step 9: Create a Google Sheet

1. Open Google Sheets.
2. Create a blank spreadsheet.
3. Rename it:

`Student Query Tracker`

1. Rename the first sheet to `Sheet1`, if needed.
2. Add these column headings in the first row:

| Student Name | Question | AI Response | Status |
| --- | --- | --- | --- |

Keep the headings exactly as shown.

### Step 10: Add Google Sheets to n8n

1. Return to the n8n workflow.
2. Click the + button after Basic LLM Chain.
3. Search for Google Sheets.
4. Select **Append row in sheet**.

Important: Choose Append row in sheet, not Append or update row in sheet.

We want every new student question to create a new row.

### Step 11: Configure Google Sheets

Configure the following:

| Setting | Value |
| --- | --- |
| Credential | Google Sheets account |
| Resource | Sheet Within Document |
| Operation | Append Row |
| Document | Student Query Tracker |
| Sheet | Sheet1 |

Connect your Google account if you have not already done so.

### Step 12: Map the Google Sheets columns

Map the following values to the corresponding columns.

**Student Name**

```
{{ $('Webhook').item.json.body.studentName }}
```

**Question**

```
{{ $('Webhook').item.json.body.question }}
```

**AI Response**

```
{{ $('Basic LLM Chain').item.json.text }}
```

**Status**

```
Completed
```

Check that the preview below each expression displays the expected value.

### Step 13: Execute the Google Sheets node

1. Click Execute step.
2. Wait for the execution to finish.
3. Check the OUTPUT panel.
4. Open your Google Sheet.

You should see a new row containing:

| Student Name | Question | AI Response | Status |
| --- | --- | --- | --- |
| Rahul | What is inheritance in Python? | Generated AI answer | Completed |

If the row is added successfully, your Google Sheets integration is working.

---

## 6. Return the answer to the student

### Step 14: Add Respond to Webhook

1. Go back to the workflow canvas.
2. Click the + button after Google Sheets.
3. Search for Respond to Webhook.
4. Select the node.

Your normal workflow connection should now be:

Webhook → Basic LLM Chain → Google Sheets → Respond to Webhook

Make sure the Webhook node's Respond setting is configured as Using Respond to Webhook Node.

### Step 15: Configure the response

Inside the Respond to Webhook node:

1. Set Respond With to JSON.
2. Set the Response Body field to Expression mode.
3. Enter the following expression:

```
{{ {
  status: "success",
  studentName: $('Webhook').item.json.body.studentName,
  question: $('Webhook').item.json.body.question,
  answer: $('Basic LLM Chain').item.json.text
} }}
```

This returns the student's details and the generated answer as JSON.

---

## 7. Test the complete workflow

### Step 16: Test using the Test URL

Before publishing:

1. Open the Webhook node.
2. Click Listen for test event.
3. Copy the Test URL.
4. Open Postman.
5. Paste the Test URL.
6. Send your sample JSON request.
7. Check the execution in n8n.

Verify that:

- Gemini generates an answer.
- Google Sheets receives a new row.
- Respond to Webhook returns the answer.

### Step 17: Publish the workflow

Once all nodes work correctly:

1. Go to the workflow canvas.
2. Click Publish in the top-right corner.
3. Confirm publishing if prompted.
4. Open the Webhook node.
5. Select Production URL.
6. Copy the Production URL.

The Production URL will normally contain `/webhook/` rather than `/webhook-test/`.

### Step 18: Test continuous execution

Now open Postman.

Use:

- Method: POST
- URL: Your Production URL
- Body: raw JSON

Send the following request:

**Test 1**

```
{
  "studentName": "Priya",
  "question": "What is the difference between let, const and var in JavaScript?"
}
```

**Test 2**

```
{
  "studentName": "Arjun",
  "question": "Explain the difference between a list and a tuple in Python."
}
```

**Test 3**

```
{
  "studentName": "Sneha",
  "question": "What is the difference between INNER JOIN and LEFT JOIN in SQL?"
}
```

You should be able to send all three requests using the same Production URL.

You do not need to click Execute Workflow again for each request.

### Expected final result

Your Google Sheet should contain three separate records.

| Student Name | Question | Status |
| --- | --- | --- |
| Priya | let, const and var in JavaScript | Completed |
| Arjun | List vs Tuple in Python | Completed |
| Sneha | INNER JOIN vs LEFT JOIN in SQL | Completed |

The AI Response column should contain the corresponding generated answers.

---

## 8. Common errors and solutions

| Error | Possible reason | Solution |
| --- | --- | --- |
| Webhook URL stops working | Test URL is being used | Publish and use Production URL |
| No AI output | Model or prompt is not configured correctly | Check Basic LLM Chain and Gemini connection |
| Google Sheets error | Wrong operation selected | Use Append row in sheet |
| Matching columns required | Append or update operation selected | Change to Append Row |
| Student name is empty | Incorrect Webhook expression | Check the incoming request body |
| AI response is empty | Incorrect output field mapping | Verify the Basic LLM Chain output field |
| Webhook does not return an answer | Respond node is missing or not configured | Check Respond to Webhook settings |

## 9. Additional challenges

Once the basic workflow works, try these improvements:

**Challenge 1: Add a timestamp**

Add a new column called Submitted At and store the date and time of each student question.

**Challenge 2: Categorise questions**

Ask Gemini to identify whether the question belongs to:

- Python
- JavaScript
- React
- SQL
- Other

Save the category in Google Sheets.

**Challenge 3: Improve the AI response**

Modify the system prompt so the AI also provides:

- One practical coding task.
- One interview question.
- One short quiz question.

**Challenge 4: Handle missing information**

Try sending a request without a student name or question. Think about how you could validate the input before sending it to Gemini.

## 10. Final submission checklist

- [ ]  
    
    Created the n8n workflow.
    
- [ ]  
    
    Configured the Webhook node.
    
- [ ]  
    
    Connected Basic LLM Chain.
    
- [ ]  
    
    Connected Google Gemini Chat Model.
    
- [ ]  
    
    Tested the AI-generated answer.
    
- [ ]  
    
    Created the Google Sheet.
    
- [ ]  
    
    Configured Append Row.
    
- [ ]  
    
    Mapped all four columns correctly.
    
- [ ]  
    
    Added Respond to Webhook.
    
- [ ]  
    
    Tested the complete workflow.
    
- [ ]  
    
    Published the workflow.
    
- [ ]  
    
    Tested multiple requests using the same Production URL.
    
- [ ]  
    
    Verified all records in Google Sheets.
    

## 11. Learning outcomes

By completing this project, you should understand:

1. How webhooks receive data from external applications.
2. How to integrate an AI model into an automation workflow.
3. How to write prompts for an AI assistant.
4. How to connect n8n with Google Sheets.
5. How to map data between different workflow nodes.
6. How to use Postman to test API requests.
7. The difference between Test and Production Webhook URLs.
8. How to build an automated workflow that handles multiple requests.

**Final deliverable:** A working AI Student Query Assistant that accepts student questions, generates answers using Gemini, stores records in Google Sheets, and returns answers through the same continuously available Production Webhook URL.

# FrontEnd

image.png

```html

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>AI Student Assistant</title>

    <!-- Connecting CSS -->
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <div class="container">

        <h1>AI Student Assistant</h1>

        <p>Ask your technical questions and get AI-powered answers.</p>

        <form id="questionForm">

            <label for="studentName">Student Name</label>

            <input
                type="text"
                id="studentName"
                placeholder="Enter your name"
                required
            >

            <label for="question">Your Question</label>

            <textarea
                id="question"
                placeholder="Enter your technical question"
                required
            ></textarea>

            <button type="submit" id="submitButton">
                Submit Question
            </button>

        </form>

        <div id="status"></div>

        <div id="answerBox" class="answer-box">

            <h3>AI Generated Answer</h3>

            <div id="answer"></div>

        </div>

    </div>

    <!-- Connecting JavaScript -->
    <script src="script.js"></script>

</body>
</html>

```

```css

/* General page styling */

body {
    font-family: Arial, sans-serif;
    background-color: #f1f5f9;
    margin: 0;
    padding: 40px 15px;
}

/* Main container */

.container {
    max-width: 600px;
    margin: auto;
    background-color: white;
    padding: 30px;
    border-radius: 12px;
    box-shadow: 0 4px 15px #00000015;
}

/* Heading */

h1 {
    text-align: center;
    color: #243b53;
}

p {
    text-align: center;
    color: #52606d;
}

/* Form labels */

label {
    display: block;
    margin-top: 18px;
    font-weight: bold;
    color: #334155;
}

/* Input fields */

input,
textarea {
    width: 100%;
    box-sizing: border-box;
    padding: 12px;
    margin-top: 8px;
    border: 1px solid #cbd5e1;
    border-radius: 6px;
    font-size: 15px;
}

textarea {
    min-height: 110px;
    resize: vertical;
}

/* Submit button */

button {
    width: 100%;
    padding: 13px;
    margin-top: 20px;
    background-color: #2563eb;
    color: white;
    border: none;
    border-radius: 6px;
    font-size: 16px;
    cursor: pointer;
}

button:hover {
    background-color: #1d4ed8;
}

button:disabled {
    background-color: #94a3b8;
    cursor: not-allowed;
}

/* Status message */

#status {
    margin-top: 15px;
    text-align: center;
    color: #334155;
}

/* Answer section */

.answer-box {
    display: none;
    margin-top: 25px;
    padding: 18px;
    background-color: #eff6ff;
    border-radius: 8px;
    line-height: 1.6;
}

.answer-box h3 {
    color: #1d4ed8;
}

#answer {
    white-space: pre-wrap;
    overflow-wrap: anywhere;
}

```

```jsx
// 1. n8n Production Webhook URL

const WEBHOOK_URL = "https://student-query.app.n8n.cloud/webhook/1b95a75f-4375-4ca2-b01a-6fde49b366ea";

// 2. Get HTML elements

const form = document.getElementById("questionForm");

const statusBox = document.getElementById("status");

const answerBox = document.getElementById("answerBox");

const answerElement = document.getElementById("answer");

const submitButton = document.getElementById("submitButton");

// 3. Handle form submission

form.addEventListener("submit", async function(event) {

    event.preventDefault();

    // Get student details

    const studentName = document
        .getElementById("studentName")
        .value.trim();

    const question = document
        .getElementById("question")
        .value.trim();

    // 4. Validate inputs

    if (!studentName || !question) {

        statusBox.textContent = "Please fill in all fields.";

        return;

    }

    // 5. Show loading message

    submitButton.disabled = true;

    submitButton.textContent = "Generating Answer...";

    statusBox.textContent =
        "Please wait while AI prepares your answer.";

    answerBox.style.display = "none";

    answerElement.textContent = "";

    try {

        // 6. Send data to n8n Webhook

        const response = await fetch(WEBHOOK_URL, {

            method: "POST",

            headers: {
                "Content-Type": "application/json"
            },

            body: JSON.stringify({

                studentName: studentName,

                question: question

            })

        });

        // 7. Read response from n8n

        const responseText = await response.text();

        let data;

        try {

            data = JSON.parse(responseText);

        } catch {

            throw new Error(
                "Invalid response received from n8n."
            );

        }

        // 8. Check HTTP response

        if (!response.ok) {

            throw new Error(
                data.message || "Server error: " + response.status
            );

        }

        // 9. Get AI-generated answer

        const aiAnswer = data.answer;

        if (!aiAnswer) {

            throw new Error(
                "AI response was not received. Check your n8n response configuration."
            );

        }

        // 10. Display answer on webpage

        answerElement.textContent = aiAnswer;

        answerBox.style.display = "block";

        statusBox.textContent = "Your answer is ready!";

    } catch (error) {

        // 11. Handle errors

        console.error("Error:", error);

        statusBox.textContent =
            "Something went wrong: " + error.message;

    } finally {

        // 12. Enable button again

        submitButton.disabled = false;

        submitButton.textContent = "Submit Question";

    }

});
```

click on respond to weebhook after searching and then follow this

image.png

then click on weebhook node and add origin as CORS and add url of frontend 
install live server and right click on html

An AI-powered student assistant web app that sends technical questions to an n8n webhook and displays the generated answer.

## Run locally

Open `index.html` in a browser, or serve the project with a local static server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Files

- `index.html` - Application interface
- `style.css` - Page styling
- `script.js` - Form handling and webhook integration
