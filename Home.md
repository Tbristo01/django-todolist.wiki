# Django-Todolist: Your Digital Task Companion !

Dive into the simplistic brilliance of Django-Todolist, encapsulating core web app functionalities:

- **User-centric Experience**: With account and login capabilities, ensuring a tailored user journey.
- **Versatile API**: Catering to all your integrative needs, streamlining data flow.
- **Engaging Interactive UI**: Enhancing task management with a user-friendly touch.

![Screenshot 1](pics/Screenshot1.png)

# Quick Start - 🚀 Django-TodoList Local Setup Guide 🚀

1️⃣ Prerequisites:
- Docker (https://www.docker.com/get-started)
- Python (https://www.python.org/downloads/)

2️⃣ Clone:
```git clone https://github.com/your-username/Django-TodoList.git && cd Django-TodoList```

3️⃣ Update `Django-TodoList/todolist/settings.py`:
- Set `DEBUG = True`
- Update `SECRET_KEY = "{your_secret_key}"`

4️⃣ Docker Build & Run:
```docker build -t django-todolist:latest . && docker run -p 8000:8000 django-todolist```

5️⃣ Access:
Open http://localhost:8000 in your browser.

✅ Done!```

NOTE : YOU CAN ALWAYS UTIZLE - quick_start.py 

# ⚙️ TOOLS BEING USED IN THE PIPELINE
- :octocat: **GitHub**: Used for version control.
- :gear: **GitHub Actions**: Used as the CI/CD tool for automating workflows.
- :shield: **GitGuardian**: Used to scan the codebase for exposed secrets, IP addresses, and API keys.
- :mag: **CodeQL**: Used for static code analysis to find vulnerabilities in the code.
- :whale: **Docker**: Used to build container images for the application.
- :microscope: **Trivy**: Used to scan the Docker images for vulnerabilities.
- :white_check_mark: **Django Test Framework**: Used to write and execute test cases for the Django application.
- :package: **Docker Hub**: Used to host and share the Docker images.
- :cloud: **Amazon EC2**: Used to host and run the web application.
