## 1. Project Overview
The Accessibility Police is a Python-based website accessibility checker that identifies common accessibility issues in webpage HTML. The goal is to make accessibility testing more approachable by turning technical findings into explanations that describe how an issue could affect users.
The app takes a website URL, retrieves its HTML, analyzes the page for potential accessibility issues, and displays the results through a Streamlit web interface. Each finding includes an issue category, severity level, affected HTML element, description, relevant Web Content Accessibility Guidelines (WCAG) reference, potential user impact, and a recommended fix.
The project is intended as an initial accessibility screening tool rather than a replacement for a comprehensive accessibility audit. It focuses on issues that can be identified through static HTML analysis and presents findings in a way that can be understood by both technical and nontechnical users.

### 1.1 Project Structure
- app.py: Handles the Streamlit interface and displays results.
- accessibility_checker.py: Retrieves webpages, parses HTML, and performs accessibility checks.
- requirements.txt: Contains the required Python packages

## 2. Implemented Project Specs
