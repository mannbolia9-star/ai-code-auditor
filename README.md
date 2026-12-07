AI Code Auditor

A browser-based tool for auditing AI-generated JavaScript, TypeScript, and Python code. Detect plausible bugs, technical debt, duplicated logic, deprecated APIs, and code patterns that may indicate AI-generated mistakes.

Everything runs locally in your browser. Your source code is never uploaded.

Features
Bug Detection: Identifies common programming mistakes, deprecated APIs, unsafe patterns, and potentially hallucinated methods.
Technical Debt Analysis: Detects long functions, duplicated code, deeply nested logic, inconsistent naming conventions, and unresolved TODOs.
Code Understanding: Generates questions to help developers understand and take ownership of individual functions.
AI Fix Prompt: Creates a structured prompt that can be copied into an AI assistant to request targeted fixes.
Risk Scoring: Provides separate bug-risk and maintainability health scores.
Progress Tracking: Track which functions you can confidently explain.
Language Detection: Automatically detects JavaScript, TypeScript, or Python.
Privacy First: All analysis happens directly in your browser. No server or code upload required.
Dark Mode: Supports system dark mode and manual theme preferences.
Supported Languages
JavaScript
TypeScript
Python
Getting Started
Option 1: Run Locally
Clone the repository:
bash
git clone https://github.com/YOUR-USERNAME/ai-code-auditor.git

Open the project folder:
bash
cd ai-code-auditor

Open index.html in your browser.

No installation, build tools, backend, or dependencies are required.

Option 2: Use GitHub Pages
Open your repository's Settings.
Navigate to Pages.
Select Deploy from a branch.
Choose the main branch.
Select / (root) as the folder.
Save your settings.

Your application will be available through your GitHub Pages URL.

How to Use
Open the application.
Paste your JavaScript, TypeScript, or Python source code into the editor.
Select a language or use automatic detection.
Click Audit code.
Review the findings and their severity.
Open Understand it to test your understanding of individual functions.
Open Fix prompt to generate a prompt for your AI coding assistant.
Finding Categories
Category	Description
Bug	Potential runtime errors and incorrect API usage
Technical Debt	Maintainability and code quality issues
High	Higher-priority findings
Medium	Findings worth reviewing
Low	Minor issues and improvements
Privacy and Security

Privacy is a core design principle.

Source code is processed locally in the browser.
No source code is sent to a backend.
No account or API key is required.
Function understanding progress is stored locally in browser storage.

Note: This is a static analysis tool, not a complete security scanner or replacement for testing, code review, or a dedicated static analysis engine. Findings are heuristic and may include false positives or miss issues.

Technology Stack
HTML5
CSS3
Vanilla JavaScript
Regular-expression-based static analysis
Browser Local Storage
Google Fonts (IBM Plex Sans and IBM Plex Mono)
Project Structure
text
ai-code-auditor/
├── index.html
├── README.md
└── LICENSE

Future Improvements
More comprehensive static analysis.
Additional programming language support.
Customizable audit rules.
Exportable audit reports.
Improved security vulnerability detection.
Integration with development workflows.
More advanced AI-generated code pattern detection.
Contributing

Contributions, suggestions, and bug reports are welcome.

Fork this repository.
Create a new branch.
Make your changes.
Submit a pull request.
License

This project is licensed under the MIT License. See the LICENSE file for details.

Built to help developers review, understand, and take ownership of AI-generated code.
