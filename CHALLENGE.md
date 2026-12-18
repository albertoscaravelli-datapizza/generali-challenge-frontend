# Generali Tech Talent Challenge — Frontend Engineer
## General information
Build a chat interface in React and TypeScript, connected to the backend provided.
The user must be able to log in, upload PDFs, ask questions and consult the sources associated with
the answers. The backend simulates the chatbot: your task is to build the interface and integrate it
with the APIs.
Materials provided
In the repository https://github.com/albertoscaravelli-datapizza/generali-challenge-frontend you will find the FastAPI mock backend,
Docker Compose, the challenge PDFs and the README with startup instructions.
Clone the repository and follow the README. Explore and try the APIs through Swagger at
http://localhost:8000/docs. Use the PDFs provided: the backend rejects other files.
Time and tools
The estimated effort is 4 hours of actual work. For the deadline, refer to the email with which you
received this document.
You are free to choose any other dependencies. Use Claude Code, provided by Generali, for AI
assistance during the challenge.
## Task
Task 1 — Build the interface and integrate the backend
Follow the API contract described in the README and in Swagger. The flow must include:
• Login and documents. Integrate the simulated login via user_id and cookie, showing errors for
empty, too long or disallowed identifiers. Allow PDF upload and show the list, status and errors.
• Chat. Allow users to send questions and display answers progressively via NDJSON streaming.
Handle waiting, completion and interruptions.
• Sources. Show the document, page and excerpt for each citation. Represent the reference areas
on the PDF, on a preview, or with understandable textual coordinates.
• History. Allow users to reopen conversations, keeping the association between chats, messages
and sources correct.
Support Markdown and HTML with XSS protection. If the user switches conversation while an answer
is arriving, the data must stay associated with the correct chat.

Task 2 — Verify that it works
Prepare reproducible checks on login and upload, fragmented or interrupted streaming, switching
chat during an answer, source association and safe rendering. Keep the results, state the limitations
observed and verify any fixes.
## Deliverables and submission
Deliverable 1 — Project repository
Upload to a private GitHub repository:
• Source code and dependencies.
• Frontend Dockerfile; Docker Compose for the frontend is optional.
• README covering startup, connection to the backend, cookie configuration, technical choices and
parts not completed.
• Instructions and results of the Task 2 checks.
You can work in a copy of the repository provided or in a separate one, documenting how to start
both components. You can choose build tools and UI libraries.
Grant repository access to the GitHub account [albertoscaravelli-datapizza](https://github.com/albertoscaravelli-datapizza).
Deliverable 2 — AI usage document
Prepare a short document in PDF, Word or Markdown that describes:
1. Tools and activities. Describe how you used Claude Code for activities such as design, writing
code, testing or fixing errors.
2. Contributions and decisions. Give significant examples of what you asked for and what you
obtained. Explain which suggestions you accepted, modified or discarded, and why.
3. Checks and limitations. Describe how you checked the correctness of the AI’s contributions,
which problems you found and how you dealt with them. Link the examples to the code, tests or
results of the project.
You may include conversation excerpts that help illustrate the examples, removing credentials and
confidential data.
Submit by replying to the email with which you received this challenge: attach the
document and include in the message the repository link and the commit or tag of the
submitted version.
