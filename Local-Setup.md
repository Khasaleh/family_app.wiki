To make the family app running on local, clone 3 repos:

# Python Setup

Setup Python server (git repo - https://github.com/Khasaleh/family_app_python)

Install Python3 from python.org website

Open cmd at flask_app.py file path, and run the command

python flask_app.py:

it will fail, asking for libraries to be installed so use,

pip install <library Name> which is missing (just when PIL is coming use pip install pillow)

to run the server use python flask_app.py.


# Springboot Setup
Setup springboot microservice (git repo - https://github.com/Khasaleh/family_app_code )

Install MYSQL (and create a schema to link set root password to update “application.properites” file with the schema, user, pass for db.

Install java 11, and preferred IDE. (install lombok for IDE)

clone repo

start the microservice (auto create DB tables and default roles inserted, default Admin use will be updated later to be generated at the first run).


# Angular Setup
Setup Angular (https://github.com/Khasaleh/family_app_angular )

Install NodeJs from nodejs.org

clone repo, open cmd in its path and run the command


npm install -g @angular/cli
then to start the app run command

ng serve

after all go to browser and open http://localhost:4200/ 

register new User

and go to db to enable it from users table, change the 0 in enabled field to 1 as an integer “means update the query when applying it” after you can login

 