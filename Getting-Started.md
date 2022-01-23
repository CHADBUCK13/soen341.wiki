### Setup local environment

**Step 1** 
- Click: https://code.visualstudio.com/docs/python/tutorial-django#_prerequisites
- Follow prerequisite steps in this tutorial. No need to do the rest because it has been done already for the repo. 

**Step 2** 
- Click: https://code.visualstudio.com/docs/python/tutorial-django#_create-a-project-environment-for-the-django-tutorial
- Follow steps 4 and 5


### Start project

**Step 1** 
- Open the workspace named ecommerce which is in the .venv/project/ecommerce folder

**Step 2** 
- Press f5 <br/>
**or**
- Make sure your terminal is open in the ecommerce folder
- Enter `python ../manage.py runserver` 

**Step 3** 
- Either ctrl + click on http://127.0.0.1:8000/ or type it into your browser


### Errors

- **If you get this error:** _ImportError: Couldn't import Django. Are you sure it's installed and available on your PYTHONPATH environment variable? Did you forget to activate a virtual environment?_ <br/>
Do
`cd ..\..\..`
`.venv\scripts\activate`
Then cd back to the correct folder or open a new terminal

- **If you get this popup:** _Select Python Interpreter_ or _could not resolve django_ <br/>
Press ctrl+shift+p and search for select python interpreter and choose the one with the path that includes .venv
