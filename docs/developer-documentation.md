## 1. Project Overview
The Accessibility Police is a Python-based website accessibility checker that identifies common accessibility issues in webpage HTML. The goal is to make accessibility testing more approachable by turning technical findings into explanations that describe how an issue could affect users.
The app takes a website URL, retrieves its HTML, analyzes the page for potential accessibility issues, and displays the results through a Streamlit web interface. Each finding includes an issue category, severity level, affected HTML element, description, relevant Web Content Accessibility Guidelines (WCAG) reference, potential user impact, and a recommended fix.
The project is intended as an initial accessibility screening tool rather than a replacement for a comprehensive accessibility audit. It focuses on issues that can be identified through static HTML analysis and presents findings in a way that can be understood by both technical and nontechnical users.

### 1.1 Project Structure
- `app.py`: Handles the Streamlit interface and displays results.
- `accessibility_checker.py`: Retrieves webpages, parses HTML, and performs accessibility checks.
- `requirements.txt`: Contains the required Python packages

## 2. Implemented Project Specs
### 2.1 Implemented Features
The following functionality is currently implemented:
- Website URL input through a Streamlit interface.
- HTML retrieval using Requests.
- HTML parsing using BeautifulSoup.
- Nine automated accessibility checks.
- Severity levels: High, Medium, and Low.
- WCAG references for identified issues.
- Descriptions of potential user impact.
- Recommended fixes for identified issues.

### 2.2 Accessibility Checks
The current version runs nine accessibility checks:
- **Missing page title** (WCAG 2.4.2) - Identifies pages without a descriptive title.
- **Missing alt text** (WCAG 1.1.1) - Identifies images without an alt attribute.
- **Form input without label** (WCAG 1.3.1, 3.3.2) - Identifies form inputs that don’t have an associated accessible label.
- **Incorrect heading structure** (WCAG 1.3.1) - Identifies problematic heading hierarchies, such as skipped heading levels.
- **Empty link** (WCAG 2.4.4) - Identifies links that don’t have a discernible accessible name.
- **Missing language attribute** (WCAG 3.1.1) - Identifies HTML documents that don’t declare a primary language.
- **Empty heading** (WCAG 1.3.1) - Identifies heading elements without meaningful content.
- **Empty button** (WCAG 4.1.2) - Identifies buttons that don’t have an accessible name.
- **Missing table headers** (WCAG 1.3.1) - Identifies data tables that lack appropriate header cells.

An important note is that a found issue doesn’t always represent a confirmed WCAG failure. Some issues require manual review to determine if the element is actually inaccessible.

## 3. Technical Architecture & Application Flow
The general workflow is:
```
User enters URL
--> get_webpage
--> Retrieve HTML
--> parse_html
--> BeautifulSoup Object
--> analyze_page
--> Run Accessibility Checks
--> Return Issue Dictionaries
--> Display Results
```
### Main Functions
**Module**: accessibility_checker.py
- `get_webpage(url)`: Retrieves webpage HTML using Requests.
- `parse_html(html)`: Parses HTML using BeautifulSoup.
- `check_page_title(soup)`: Checks for a missing page title.
- `check_images(soup)`: Checks images for alt attributes.
- `check_forms(soup)`: Checks form inputs for labels.
- `check_headings(soup)`: Checks heading structure.
- `check_links(soup)`: Checks for empty links.
- `check_language(soup)`: Checks for a missing language attribute.
- `check_empty_headings(soup)`: Checks for empty headings.
- `check_empty_buttons(soup)`: Checks for empty buttons.
- `check_table_headers(soup)`: Checks for missing table header cells.
- `analyze_page(soup)`: Runs the accessibility checks and collects findings.

**Module**: app.py

The Streamlit app takes the URL, calls the accessibility checker, and displays the returned issues. Results are shown in individual cards and include the issue type, severity, affected HTML, WCAG reference, user impact, and recommended fix.

## 4. Installation & Deployment Considerations
The user-facing installation and startup instructions are documented in `README.md`.
The application requires:
- Python (3.14)
- Requests
- BeautifulSoup4
- Streamlit

No API keys, databases, or administrator privileges are required.

Developers should be aware that some websites might block automated requests. In addition, websites that rely heavily on JavaScript might not return all their content through Requests.

## 5. Known Issues & Limitations
The program has several limitations:
- **False positives**: Some accessible elements might be flagged because their labels or accessible names are provided through alternative HTML or ARIA.
- **JavaScript content**: The checker doesn't execute JavaScript, so that content might be missed.
- **Incomplete WCAG coverage**: Only nine categories of potential issues are checked.
- **Manual review required**: The automated findings aren’t always confirmed WCAG violations and sometimes need to be reviewed in context.

## 6. Future Development
Potential improvements include:
- Expanding testing to improve accuracy and reduce false positives.
- Adding checks for additional ARIA attributes.
- Implementing color contrast analysis.
- Allowing users to export results as CSV, JSON, or PDF.

## 7. Conclusion
The Accessibility Police provides a foundation for identifying common website accessibility issues through automated HTML analysis. Although it doesn't replace an accessibility audit, it helps users recognize potential accessibility problems and understand how those problems may affect others.
