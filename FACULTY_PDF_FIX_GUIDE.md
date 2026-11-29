# Faculty Access Token and PDF Download Fix

This update fixes two faculty-dashboard issues:

1. The faculty page now has a password-style **Faculty Access Token** field.
2. Saving faculty information and generating a timetable now send the token in the `X-Faculty-Token` request header.
3. The **Download Timetable PDF** button now requests a real PDF from the Flask backend instead of opening the browser print dialog.
4. `reportlab` is added to `requirements.txt` for server-side PDF generation.

## Required Render setup

The token is intentionally not hard-coded into the project. Configure it as a Render secret:

1. Open the `timewise-ai` Web Service in the Render dashboard.
2. Open **Environment**.
3. Add or update this environment variable:
   - Key: `FACULTY_ADMIN_TOKEN`
   - Value: a private random string of at least 24 characters (use 32+ characters).
4. Save the environment change and allow Render to redeploy/restart the service.
5. Open `/faculty` and enter the exact same token in the **Faculty Access Token** field.

Do not commit the real token to GitHub, put it in frontend source code, or share it in screenshots. If the token is changed in Render, enter the new value on the faculty page.

## Deploying this ZIP

Replace the project files in your GitHub repository with the contents of this updated ZIP and push the changes. Render should rebuild using `requirements.txt`, install ReportLab, and deploy the new backend/frontend.

After deployment:
- Enter the Render token on `/faculty`.
- Save at least one faculty assignment.
- Generate the weekly timetable.
- Click **Download Timetable PDF**. The browser should download a `.pdf` file.

## Validation notes

- JavaScript syntax was checked with Node.js.
- Python syntax for `backend/app.py` was checked.
- The full pytest suite could not be run in this inspection environment because Flask is not installed here. Render installs dependencies from `requirements.txt` during deployment.
