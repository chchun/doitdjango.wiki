### Blog App  만들기 

`python manage.py startapp blog`

blog 폴더아래 ,  admin.py, apps.py, model.py, tests,py,  views.py 생성됨. 

### single_pages 앱 만들기 

`python manage.py startapp singles_pages`

## setting.py 에 앱 추가 
`INSTALLED_APPS = [
    'django.contrib.admin',

    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    **'blog',**
    **'single_pages',**
]`

## model 만들기 .
  models.py 생성 

이후 
`**PS D:\github\python\doitdjango> python manage.py makemigrations**
Migrations for 'blog':
  blog\migrations\0001_initial.py
    - Create model Post
**PS D:\github\python\doitdjango> python manage.py migrate**
Operations to perform:
  Apply all migrations: admin, auth, blog, contenttypes, sessions
Running migrations:
  Applying blog.0001_initial... OK
PS D:\github\python\doitdjango>
`