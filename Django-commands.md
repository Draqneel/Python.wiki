# COMMANDS  
  
*Creating a project*  
`django-admin startproject mysite`  
  
*Starting server*  
`python manage.py runserver`  
  
*Create new subproject*  
`python manage.py startapp`  
  
*Migrate database in application*  
`python manage.py makemigration`  
  
*Generate all migrations*  
`python manage.py migrate`  
  
*Algorythm for adding pages*  
````PYTHON
* settings.py => INSTALLED_APPS => add app name  
* urls.py => urlpatterns => add url('http_url_name/', include('http_url_name.urls')),  
* create "urls.py" and add in urlpatterns = [url(r'http_red', views.index, name='index')]  
* in file views.py create method index(request) return render(request, 'path to html from resources')
````  
  
*Use djngo in non-django project*  
````PYTHON
import django
from django.conf import settings
from myapp import myapp_defaults

settings.configure(default_settings=myapp_defaults, DEBUG=True)
django.setup()

# Now this script or any imported module can use any part of Django it needs.
from myapp import models
````
  


