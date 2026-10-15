# django_job_portal

# Job Portal & Recruitment Management System

A web-based job portal built with Python and Django that connects job seekers with recruiters. Candidates can explore jobs and track applications, while recruiters can manage job postings and hiring decisions.

## Features

### Candidate
- Register, log in, and log out
- Browse, search, and filter jobs
- View job and company details
- Apply for jobs and prevent duplicate applications
- Upload and manage resume/profile information
- Track application status through a dashboard

### Recruiter
- Manage company profile
- Create, view, edit, and delete job postings
- View applicants for posted jobs
- Update application status
- Track jobs, applicants, shortlisted candidates, and selected candidates

### Security and Validation
- Role-based access control
- Recruiter ownership checks for job and application management
- Form validation and duplicate application prevention
- Handling of invalid or nonexistent URLs

## Technologies Used

- Python
- Django
- Django ORM
- SQLite
- HTML
- CSS
- Bootstrap
- JavaScript
- Git and GitHub

## Installation

1. Clone the repository:

   ```bash
   git clone YOUR_GITHUB_REPOSITORY_URL
   cd job_portal
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv venv
   ```

   Windows PowerShell:

   ```powershell
   .\venv\Scripts\Activate.ps1
   ```

3. Install dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Apply database migrations:

   ```bash
   python manage.py migrate
   ```

5. Create an administrator account if needed:

   ```bash
   python manage.py createsuperuser
   ```

6. Start the development server:

   ```bash
   python manage.py runserver
   ```

7. Open the application:

   http://127.0.0.1:8000/

## Testing

The project has been manually tested for:
- Candidate application workflow
- Recruiter job and applicant management
- Application status updates
- Duplicate application prevention
- Role-based access restrictions
- Form validation and invalid URL handling
- Dashboard statistics and data persistence

## Future Improvements

- Deploy the application to a production server
- Add automated tests
- Use PostgreSQL for production
- Add email notifications
- Improve resume management and reporting

## Author

Abhishek

GitHub: https://github.com/abhishekkesari9955