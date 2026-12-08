# The Accessibility Police - An Automated Website Accessibility Checker
Class project for HCI 5840

## Project Overview
An automated website accessibility checker that analyzes HTML for common WCAG issues, identifies affected elements, and explains their potential impact on users.

The app scans a website and checks for common accessibility issues based on the Web Content Accessibility Guidelines (WCAG). It provides users with a list of potential issues, their severity, the relevant WCAG guidelines, the potential impact on users, and a recommended fix. 

## Project Structure
`app.py`: Runs the Streamlit app and displays the user interface.

`accessibility_checker.py`: Contains the Python functions for retrieving websites, parsing HTML, and checking for accessibility issues. Also runs the CLI version of the app.

`requirements.txt`: Lists the Python packages needed to run the project.

## Requirements & Setup
### Software Requirements
The following software is needed to run the project:
- Python (3.14)
- A web browser
- Git

### Installing the project 
- Clone the repo.
- Open a terminal or command prompt.
- Navigate to the project folder.
- Install the required Python packages from `requirements.txt`. (This installs the dependencies needed to run the app, including Streamlit, Requests, and Beautiful Soup.)

## How to Use the Application
Step 1: Open the terminal in the project folder and run: `streamlit run app.py`. The application will start in your browser.

Step 2: Enter a website URL. On the homepage, you will see a text field where you can enter a website URL that you want to analyze. Then, click the Analyze Website button.
<img width="1175" height="417" alt="image" src="https://github.com/user-attachments/assets/197397a1-eaf7-44da-b5cb-5249af82116a" />

Step 3: Review the results. Once the parsing is complete, the app will display the results. The GUI is divided into two main sections: Issues by Type and Issue Results. Each issue is displayed in its own card, with a colored border indicating severity. (Red = High, Yellow = Medium, Green = Low)
<img width="1149" height="780" alt="image" src="https://github.com/user-attachments/assets/ee8f2ee1-66e6-4c31-b332-420924d8e93f" />

Each issue card provides additional information to help users understand the accessibility issue.

The cards include:

- **Issue Title**: Identifies the type of accessibility issue.
- **Severity**: Indicates the assigned severity level.
- **Description**: Explains what the program identified.
- **HTML Element**: Displays the associated HTML code.
- **WCAG**: Identifies the related WCAG guideline.
- **User Impact**: Explains how the issue could affect someone using the website.
- **Recommended Fix**: Provides a suggestion for addressing the issue.

## Known Limitations
Current limitations include:
- **Static HTML analysis**: The app only analyzes the HTML returned by a website. It doesn't evaluate JavaScript.
- **Potential false positives**: Some findings may require manual review to determine if they're actually accessibility issues.
- **WCAG coverage**: The app only checks against certain WCAG criteria and doesn't evaluate every WCAG requirement. 
