# ApplyPilot

## Group members

| Member | CMS ID |
| --- | --- |
| Junaid Ali | **221-25-0003** |
| Rizwan Ali | **221-25-0005** |
| Sidrat-ul-Muntha | **221-25-0001** |
| Noor Muhammad | **221-26-27** |

ApplyPilot is a web portal that helps students and job seekers discover opportunities that fit their background. A user can search for jobs, scholarships, or university professors by sharing a resume or search preferences. An n8n workflow uses AI and web research to find and score relevant matches, prepare tailored CVs or outreach drafts, and save the results for review.

ApplyPilot is an assistant, not an automatic application service: users review the results and approve outreach themselves.

## What it can do

- **Job search:** Upload a PDF resume and specify a target role and location. The workflow looks for matching jobs and prepares a tailored CV.
- **Scholarship search:** Set a degree level, field, countries, funding type, and keywords. An academic CV is optional.
- **Professor search:** Upload a CV and set a region, degree or position, and research area to find relevant faculty.
- **Review and export:** View saved matches, filter by email, open source links, preview tailored CVs, and export results to Excel.
- **Track activity:** See recent results and switch between light and dark themes.

## How it works

1. The user enters search details in the portal and submits a form.
2. The portal sends the form data and, where required, a PDF resume to the matching n8n webhook.
3. The workflow extracts resume text, researches relevant opportunities, and scores matches.
4. It prepares tailored CV and outreach content and sends an approval email or Gmail draft, depending on the workflow path.
5. Results are saved to the configured Google Sheet (`MasterLog`); the portal retrieves and displays them.

The workflow and its external services must be configured before searches, result loading, or email features will work.

## Files and responsibilities

| File | Purpose |
| --- | --- |
| `index.html` | The complete front-end: page layout, styling, navigation, forms, result display, search requests, and exports. |
| `ApplyPilot_Updated_Workflow.json` | Importable n8n workflow for job, scholarship, and professor searches; AI research and tailoring; Gmail approvals; and Google Sheets logging/results. |
| `MasterLog.xlsx` | Local Excel workbook associated with the results log. The running workflow reads and writes to the Google Sheet configured in n8n. |
| `Gemini_Generated_Image_wpxa9zwpxa9zwpxa.jpeg` | Image used for the ApplyPilot brand mark. |
| `resume.pdf` | PDF resume included in the project files; it can be used as a test input only with the owner's permission. |
| `.env` | Environment/configuration file. Do not publish or share its contents if it contains credentials or private settings. |

## Run the portal

1. Open `index.html` in a browser, or serve this folder using a static web server.
2. In the portal, open **Settings** and enter the base URL for the active n8n production webhooks, for example `https://your-n8n-host/webhook`.
3. Save the URL. It is stored in the browser's local storage on that device.
4. Submit a search from **Job Search**, **Scholarships**, or **Professors**.

The front end loads Bootstrap, Bootstrap Icons, and the Inter font from CDNs, so those resources require an internet connection. To use the search and results features, the browser must also be able to reach the n8n instance.

## Configure the n8n workflow

1. Import `ApplyPilot_Updated_Workflow.json` into an n8n instance.
2. Configure the required AI/research integrations and n8n credentials, including Gmail and Google Sheets OAuth credentials. Credentials must be configured in n8n; do not put secrets in this README or front-end code.
3. Connect the workflow to the Google Sheet used as `MasterLog`, and make sure its columns match the fields expected by the workflow. The portal settings mention adding an `application_url` column for scholarship application portals.
4. Activate the workflow and enable CORS for the website's origin. The exported workflow currently allows all origins; restrict this to the deployed portal's origin for a real deployment.
5. Enter the n8n production webhook base URL in the portal's **Settings**.

The portal uses these webhook paths under the configured base URL:

| Path | Purpose |
| --- | --- |
| `applypilot-upload-cv` | Job search and resume upload |
| `applypilot-scholarship-find` | Scholarship search |
| `applypilot-professor-find` | Professor search and CV alignment |
| `applypilot-results` | Load saved results |
| `applypilot-approval` | Record an approval decision |

## Notes

- The project is a single-page front end paired with an n8n automation workflow;
- Search results depend on the configured AI/research services, credentials, workflow activation, and Google Sheet access.
- Review generated matches and outreach before taking action. AI-generated information should be checked against the linked official source.
