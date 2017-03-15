### myweb App 디렉토리 구조
~~~~
myweb $ find . -type f -print
./db.sqlite3
./feedback/admin.py
./feedback/apps.py
./feedback/forms.py
./feedback/models.py
./feedback/templates/base.html
./feedback/templates/feedback.html
./feedback/templates/feedbacklist.html
./feedback/tests.py
./feedback/urls.py
./feedback/views.py
./manage.py
./myweb/settings.py
./myweb/urls.py
./myweb/wsgi.py
./static/bootstrap/css/bootstrap.min.css
~~~~

### myweb/settings.py
~~~~
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'home',
    'feedback'
]
~~~~

### myweb/urls.py
~~~~
from django.conf.urls import url, include
from django.contrib import admin
from home import views

urlpatterns = [
    url(r'^admin/', admin.site.urls),
    url(r'^$', views.index),
    url(r'^feedback/', include('feedback.urls')),
]
~~~~

### feedback/urls.py
~~~~
from django.conf.urls import url
from feedback import views

urlpatterns = [
    url(r'^list', views.list, name='list'),
    url(r'^create', views.create, name='create'),
    url(r'^edit/(?P<id>\d+)/$', views.edit, name='edit'),
]
~~~~

### feedback/models.py
~~~~
from django.db import models

# Create your models here.
class Feedback(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField()
    comment = models.TextField(null=True)
    createDate = models.DateTimeField(auto_now_add=True)
~~~~

### feedback/forms.py
~~~~
from django.forms import ModelForm
from .models import Feedback

class FeedbackFrom(ModelForm):
    class Meta:
        model = Feedback
        fields = ['id', 'name','email','comment']
~~~~

### feedback/view.py
~~~~
from django.shortcuts import render, redirect
from .models import *
from .forms import FeedbackFrom

def list(request):
    feedbacks = Feedback.objects.all()
    return render(request, 'feedbacklist.html', {'feedbacks': feedbacks})

def create(request):
    if request.method=='POST':
        form = FeedbackFrom(request.POST)
        if form.is_valid():
            form.save()
        return redirect('/feedback/list')
    else:
        form = FeedbackFrom()

    return render(request, 'feedback.html', {'form': form})

def edit(request, id):
    fb = Feedback.objects.get(pk=id)
    if request.method=='POST':
        form = FeedbackFrom(request.POST, instance=fb)
        if form.is_valid():
            form.save()
        return redirect('/feedback/list')
    else:
        form = FeedbackFrom(instance=fb)

    return render(request, 'feedback.html', {'form': form})
~~~~

### feedback/templates/base.html
~~~~
{% load staticfiles %}

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My Web</title>

    <link rel="stylesheet" href="{% static 'bootstrap/css/bootstrap.min.css' %}">
</head>
<body>
    <div class="container">
        <h2>
            My Web
        </h2>
    </div>

    <div class="container">
        {% block title %}
        {% endblock title %}
    </div>

    <div class="container">
        {% block content %}
        {% endblock content %}
    </div>
</body>
</html>
~~~~

### feedback/templates/feedback.html
~~~~
{% extends "base.html" %}

{% block title %}
    <h3>
        Your Feedback
    </h3>
{% endblock title %}

{% block content %}
    <p>
        <a href="{% url 'list' %}">Goto List</a>
    </p>

    <div>
        <form method="POST">
            {% csrf_token %}
            <table class="table">
                {{ form.as_table }}
            </table>
            <button type="submit">저장</button>
        </form>
   </div>

{% endblock content %}
~~~~

### feedback/templates/feedbacklist.html
~~~~
{% extends "base.html" %}
{% load staticfiles %}

{% block title %}
    <h3>
        <img src="{% static 'images/note.jpg' %}" style="width:50px" />
        Feedback List
    </h3>
{% endblock title %}

{% block content %}
    <p>
        <a href="{% url 'create' %}">+ Create New</a>
    </p>

    <table class="table">
        <tr><th>Id</th><th>Name</th><th>Email</th><th>Comment</th></tr>
        {% for item in feedbacks %}
            <tr>
                <td>
                    <a href="{% url 'edit' id=item.id %}">{{ item.id }}</a>
                </td>
                <td>{{ item.name }}</td>
                <td>{{ item.email }}</td>
                <td>{{ item.comment }}</td>
            </tr>
        {% endfor %}
    </table>
{% endblock content %}
~~~~