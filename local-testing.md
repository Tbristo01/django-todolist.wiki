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


NOTE : YOU CAN ALWASY UTIZLE - quick_start.py 