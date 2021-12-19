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

**    'blog',**

    **'single_pages',**
]`
