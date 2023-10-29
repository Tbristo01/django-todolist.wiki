# Django-Todolist: Your Digital Task Companion !

Dive into the simplistic brilliance of Django-Todolist, encapsulating core web app functionalities:

- **User-centric Experience**: With account and login capabilities, ensuring a tailored user journey.
- **Versatile API**: Catering to all your integrative needs, streamlining data flow.
- **Engaging Interactive UI**: Enhancing task management with a user-friendly touch.


# 🚀 Django Quick Start Guide For Local Testing.

**NOTE**: When you need to deploy and run Python scripts that others have written, it’s important to run those in a well-managed Python environment. Otherwise, you run the risk of dependency conflicts, disorganization, and once-working scripts suddenly failing.

1. **Install `virtualenv`** (if not installed):

2. **Create a New Virtual Environment**:
- Navigate to your project directory:
  ```
  cd /path/to/your/project
  ```
- Run the following command:
  ```
  virtualenv venv_name
  ```

3. **Activate the Virtual Environment**:
- On Windows:
  ```
  .\venv_name\Scripts\activate
  ```
- On macOS and Linux:
  ```
  source venv_name/bin/activate
  ```
4. **Deactivate** (when done):

Now, you're all set to work within your virtual environment! 🐍

**Dive right into it! Just make sure you're on Python >= 3.8 (because of Django 4).**

1. Install Requirements:
<pre>pip install -r requirements.txt</pre>
2. Migrate Database:
<pre>python manage.py migrate</pre>
3. Ignite the Server!
<pre>python manage.py runserver</pre>

✨ All set? Access the magic:

🛠️ API Dashboard - (http://localhost:8000/api/)
🏠 Landing Page  - (http://localhost:8000/)


# 📌 Prerequisites for Running a Dockerfile:

1. **Docker Engine**:
   - Windows & Mac: Download from Docker's official site (https://www.docker.com/products/docker-desktop).
   - Linux: Install using your distribution's package manager.

2. **User Permissions**:
   - On Linux: Use 'sudo' or add your user to the 'docker' group.

3. **Hardware Virtualization**:
   - Ensure it's enabled in your BIOS settings.

4. **Internet Connection**:
   - Required for downloading base images.

5. **Dockerfile**:
   - The script that defines your container.

Proceed with the above prerequisites to ensure a smooth Docker setup. 🛠️


# Docker Guide for Django App 🐳

## 1. Build the Docker Image:
Build your Docker image using the provided Dockerfile in the current directory:
docker build -t my-django-app .



## 2. Run the Docker Container:
Execute the Django app within a Docker container, mapping port 8000 of your machine to port 8000 of the container:

docker run -p 8000:8000 my-django-app


## 3. Access the Django App:
Open a web browser and go to:
http://localhost:8000


## 4. Stop the Docker Container:
First, identify the container ID with:

Certainly! Here's a concise guide on how to build, execute, and stop a Docker container for a Django app using plain text markdown:

yaml
Copy code
# Docker Guide for Django App 🐳

## 1. Build the Docker Image:
Build your Docker image using the provided Dockerfile in the current directory:
<pre>docker build -t my-django-app .</pre>

## 2. Run the Docker Container:
Execute the Django app within a Docker container, mapping port 8000 of your machine to port 8000 of the container:
<pre>docker run -p 8000:8000 my-django-app</pre>

## 3. Access the Django App:
Open a web browser and go to:

http://localhost:8000

## 4. Stop the Docker Container:
First, identify the container ID with:
<pre>docker ps</pre>

Next, stop the container using its ID:
<pre>docker stop [CONTAINER_ID]</pre>

That's it! You've successfully built, executed, and stopped your Django app using Docker. Enjoy developing! 🚀
