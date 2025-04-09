Few inbuilt logins if you want to test the website incase:
- username: alice_jones
- password : password123



Pre-requests: please make sure these are exist in your environment:

asgiref==3.8.1 <br>
Django==5.1.2 <br>
django-cors-headers==4.6.0 <br>
djangorestframework==3.15.2 <br>
numpy==1.26.2 <br>
sqlparse==0.5.1 <br>
tzdata==2024.2 <br>
djangorestframework-simplejwt==5.2.2 <br>
gunicorn==23.0.0. <br>

All requirements can be found in requirements.txt

# Guide for developer:
1. Git clone this project
2. In [backend] folder, in terminal, run "python manage.py migrate", "python manage.py makemigrations", and "python populate_handshake.py", this will create and populate the database.
3. After populating database, run "python manage.py runserver" to activate backend server.
4. Open a new terminal, activate the vertual environment, then goto [frontend] folder, run "npm run dev"
5. If there is any warnig or error for npm such as "npm ERR! code MODULE_NOT_FOUND", this is because some package is missing, run "npm install" to fix it, and run "npm run dev" again.


# For non-developing user:
1. Click login or register to login/create an account. <br>
![Login pic](https://stgit.dcs.gla.ac.uk/team-project-h/2024/sh21/sh21-main/-/wikis/imageFolder/login2.png)
2. Click noticeboard for browsing all current events, or create event and post within the same page.<br>
![Noticeboard Screenshot](https://stgit.dcs.gla.ac.uk/team-project-h/2024/sh21/sh21-main/-/wikis/imageFolder/noticeboard.png)
3. Create VIP account for advanced function such as upload PDF.<br>
![VIP pic](https://stgit.dcs.gla.ac.uk/team-project-h/2024/sh21/sh21-main/-/wikis/imageFolder/VIP2.png)
4. Click Search for search function, you may also use filters in the search for advance searching.<br>
![Search pic](https://stgit.dcs.gla.ac.uk/team-project-h/2024/sh21/sh21-main/-/wikis/imageFolder/search.png)
