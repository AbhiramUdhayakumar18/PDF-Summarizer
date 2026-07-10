PDF Summarizer (n8n Workflow)
Turns a long PDF into a skimmable summary — no more scrolling through 100 pages to find the three sentences that matter.
What it does

Upload — a simple web form to drop in a PDF, with a toggle for whether to also send the result to Telegram.
Extract — pulls the raw text out of the PDF.
Summarize — sends the text to an AI model (OpenAI by default, swappable for Gemini) and asks for a structured breakdown: summary, key points, and action items.
Format — converts that structured output into a clean Markdown file.
Save — writes the .md file to local storage.
Notify (optional) — if selected, sends the summary as a document to a Telegram chat.

Output

summary-YYYY-MM-DD-<timestamp>.md containing:

Summary — a short overview of the document
Key Points — bullet list of the main takeaways
Action Items — checklist of anything actionable



Tech Stack

n8n — workflow orchestration
OpenAI API (or Gemini) — text summarization, JSON-mode structured output
Markdown — output format
Telegram Bot API — optional delivery channel

Setup

Import pdf-summarizer-workflow.json into n8n.
Add your OpenAI API credential to the "Summarize with AI" node.
(Optional) Add a Telegram credential and chat ID to the "Send to Telegram" node.
Update the local save path in "Save Markdown Locally" to match your storage setup.
Activate the workflow and open the form URL to test.
