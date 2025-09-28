python -m venv venv
source venv/bin/activate
pip install django
pip install djangorestframework
django-admin startproject core .
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver

# Criar projeto Django

pip freeze > requirements.txt

# Fazer Migracoes

python manage.py makemigrations
python manage.py migrate

pip install -r requirements.txt

# Git set up

git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/Wemesonm/drinksmachinebackend.git
git push -u origin main
