### Setup local environment

**Step 1** 
- Click: https://code.visualstudio.com/docs/python/tutorial-django#_prerequisites
- Follow prerequisite steps in this tutorial. No need to do the rest because it has been done already for the repo. 

**Step 2** 
- Click: https://code.visualstudio.com/docs/python/tutorial-django#_create-a-project-environment-for-the-django-tutorial
- Follow steps 4 and 5

### Setup Docker
**Step 1** 
- Download and install docker following instructions on installer: https://www.docker.com/products/docker-desktop

**Step 2**
- For Windows: Open **edit the system environment variables** >  **Environment Variables...** > **New...** under System  variables -> for Variable name: GOOGLE_APPLICATION_CREDENTIALS -> for variable value: a

- Open **Registry Editor** > Navigate to **Computer\HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session Manager\Environment** > Double click **GOOGLE_APPLICATION_CREDENTIALS** 
- Open credentials.json you should have via DM
- Ctrl+A, Ctrl+C to copy entire line
- Back on registry editor: replace a in value data with Ctrl+V (paste copied line from credentials and make sure it ends with _.com:"}_
- Click OK and restart your machine


### Start project

**Step 1** 
- Open the workspace named base which is in the .venv/project folder

**Step 2** 
- Make sure your terminal is open in the project folder
- Enter `docker-compose up --build` 

**Step 3** 
- Open http://localhost:8000/

Note: you will want to periodically run docker image prune to keep yourself sane if you look at your images.

### Errors
