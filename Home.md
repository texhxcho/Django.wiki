## 가상환경(Virtual Environment)
- Lightweight
- Self-contained
- 개발머신안에 여러개의 가상환경을 만들고 각 가상환경에서 다른 파이썬 버전이나 패키지를 독립적으로 설치 사용할수 있다.

### 가상환경 만들기
~~~~
$ pyvenv ~/venv1
~~~~
오류 발생시 Version 명시해서 실행함
~~~~
$ pyvenv-3.5 --without-pip venv
~~~~
### 가상환경 실행
~~~~
. ~/venv1/bin/activate
~~~~
## Django 설치
가상환경을 실행한 상태에서 pip 패키지 매니저를 이용해 설치한다.
~~~~
(venv1) $ pip install django
~~~~
특정버전 설치시
~~~~
(venv1) $ pip install django==1.10.5
~~~~
## Django 삭제
설치 여부 확인 한 후

~~~~
pip freeze |grep Django
pip uninstall Django
~~~~

## Django 프로젝트
### 프로젝트 실행
~~~~
(venv1) $ mkdir pysrc
(venv1) $ cd pysrc
(venv1) $ django-admin startproject myweb
~~~~

![](http://pythonstudy.xyz/images/django/django-new-project.png)

## Django 서버 실행
~~~~
(venv1) $ ./manage.py runserver
~~~~
http://127.0.0.1:8000 로 접속하여 확인

다른 포트 사용시
~~~~
(venv1) $ ./manage.py runserver 8080
~~~~
### Django 서버 실행 오류
다음과 같이 실행 오류가 발생하는 경우 
~~~~
(venv) (/Users/1500136/anaconda) bash-3.2$ ./manage.py runserver

ImportError: No module named 'django'
~~~~
~~~~
~/venv1/pyvenv.cfg 파일에 property 항목 중 include-system-site-packages = false 인지 확인하여 true 로 변경할 것
~~~~
## Django App
- 하나의 Django 프로젝트는 여려개의 App 으로 모듈화되어 구성된다
- 잘 모듈화 된 App 은 여러 웹 프로젝트에서 쉽게 재사용이 가능하다
- App 은 Model, View, Template, URL 맵핑 등을 독자적으로 가지고 있다.

### Django App 생성
(venv1) $ ./manage.py startapp home
![](http://pythonstudy.xyz/images/django/django-create-app.png)

### Django App 사용
home/views.py 파일에 index 추가
~~~~
 from django.shortcuts import render
 from django.http import HttpResponse

 def index(request):
    return HttpResponse("Hello, World!")
~~~~

myweb 폴더에 home App 설정 및 urls.py 설정
![](http://pythonstudy.xyz/images/django/settings-for-app.png)

![](http://pythonstudy.xyz/images/django/urls-for-app.png)

셋탕한 후 http://127.0.0.1:8000/ 로 접근하여 확인

## MTV 패턴 (Model, Template, View)

### View
- MVC Framework 에서 말하는 Controller 임
- 필요한 데이터 모델을 적절히 가공하여 웹페이지로 결과를 만들도록 하는 컨트롤러 역할임, 즉 Request 를 받아 결과인 Response 를 리턴한다.

### Template
- Template 은 UI상에 표현되는 화면
- Django Template 에서 {{변수명}} 은 해당 변수의 값을 치환하라는 의미를 갖으며, View 로부터 전달받은 Model 데이터를 화면에 출력한다.
- 다음과 같이 다양한 Template 태그를 지원한다.
- CSRF해킹 공격에 대응하는 csrf_token 태기 지원, 날짜포맷변경과 대소문자 변경
~~~~
{% if count > 0 %}
    Data Count = {{ count }}
{% else %}
    No Data
{% endif %}
 
{% for item in dataList %}
  <li>{{ item.name }}</li>
{% endfor %}
 
{% csrf_token %}

# 날짜 포맷 지정
{{ createDate|date:"Y-m-d" }}
 
# 소문자로 변경
{{ lastName|lower }}
~~~~

### Model
- Django 의 Model 은 데이터 서비스를 제공하는 Layer 이다
- Django App 안에 기본적으로 생성되는 models.py 모듈 안에 정의한다.
- models.py 안에는 여러개의 모델 클래스를 정의할 수 있으며 하나의 Model은 DB 의 하나의 Table 이 된다.
- Model 의 필드 타입 https://docs.djangoproject.com/en/1.9/ref/models/fields/#field-types

|Field Type|설명|
|---|---|
|CharField|문자열 필드 타입. 최대길이 max_length 옵션을 지정해야 함|
|TextField|대용량 문자열 필드|
|IntegerField|32비트 정수형|
|BooleanField|true/false|
|DateTimeField|날짜시간|
|DecimalField|소숫점을 갖는 10진수|
|BinaryField|이진수 데이터 저장하는 필드|
|FileField|파일업로드 필드|
|ImageField|FileField 의 파생클래스도 이미지 파일인지 체크|
|UUIDField|GUID(UUID)를 저장하는 필드|

|필드옵션|설명|
|---|---|
|null(Field.null)|null=True 이면 Null 허용|
|blank|blask=False Required|
|primary_ke|Primary Key|
|unique|Unique 임을 의미함|
|default|디폴트값을 지정함|
|db_column|컬럼명은 디폴드로 필드명을 사용하는데, 만약 다를경우 지정함|

## DB 설정과 Migration
### Migration
Model 클래스를 생성하고 난후 해당 Model 에 상응하는 DB 에 Table 을 생성하는 명령어임  
ORM(Object-Relational Mapping)
~~~~
./manage.py makemigrations
./manage.py migrate
./manage.py dbshell
<sqlite>.table
<sqlite>PRAGMA table_info(feedback_feedback);
<sqlite>select * from feedback_feedback;
~~~~
### DB 설정
settings.py 에 DATABASE 항목
~~~~
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
    }
}
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'MyDB',
        'USER': 'user1',
        'PASSWORD': 'pwd',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
~~~~

## Model ORM API

### Insert, Update
- .save()
~~~~
from feedback.models import *
from datetime import datetime
 
# Feedback 객체 생성
fb = Feedback(name = 'Kim', email = 'kim@test.com', comment='Hi', createDate=datetime.now())
 
# 새 객체 INSERT
fb.save()
~~~~
~~~~
fb = Feedback.objects.get(pk=1)
fb.name = 'Park'
fb.save()
~~~~

### Delete
~~~~
fb = Feedback.objects.get(pk=2)
fb.delete()
~~~~

### Select  
데이터를 읽어오기 위해서는 "모델클래스.objects" 사용한다
- all() : 데이터를 전체 조회
~~~~
for f in Feedback.objects.all():
    s += str(f.id) + ' : ' + f.name + '\n'
~~~~
- get() : 하나의 Row 만 가져올 때 사용
~~~~
row = Feedback.objects.get(pk=1)
~~~~
- filter() : 조건에 맞는 Row 를 가져올 때
~~~~
rows = Feedback.objects.filter(name='kim')
~~~~
- exclude() : 특정 조건을 제외한 Row 들을 가져올 때 사용
~~~~
rows = Feedback.objects.exclude(name='kim')
~~~~
- count() : row 수
~~~~
n = Feedback.objects.count()
~~~~
- order_by() : 정렬시, 역순시 "-" 기호를 사용
~~~~
rows = Feedback.objects.order_by('id', '-createData')
~~~~
- distinct() : 중복된 값을 하나로 표시
~~~~
rows = Feedback.objects.distinct('name')
~~~~
- first() : 처음값 return
~~~~
rows = Feedback.objects.order_by('name').first()
~~~~
- last() : 마지막값 return
~~~~
rows = Feedback.objects.order_by('name').last()
~~~~
- 여러 메소드를 체인으로 연결해서 사용 가능
~~~~
rows = Feedback.objects.filter(name='kim').order_by('-id').first()
~~~~





## Static 파일
- 자바스크립트, CSS, 이미지 파일
- 다음과 같이 settings.py 에 추가
~~~~
 STATICFILES_DIRS = [
     os.path.join(BASE_DIR, "static"),
 ]
~~~~

![](http://pythonstudy.xyz/images/django/static-folder.png)

## Admin
- 접근 URL : http://127.0.0.1:8000/admin/
- Admin 계정 생성
~~~~
(venv1) $ ./manage.py createsuperuser
~~~~

## Django-Suit
http://django-suit.readthedocs.io/en/develop/index.html  
### 설치
~~~~
pip install django-suit==0.2.24
~~~~
### 설정
settings.py 에 추가
~~~~
INSTALLED_APPS = (
    ...
    'suit',
    'django.contrib.admin',
)
~~~~
### html 파일에 아래 추가
~~~~
{% extends "admin/base.html" %}
~~~~

## flat-theme
https://github.com/elky/django-flat-theme

## phantom-theme
https://django-phantom-theme.readthedocs.io/en/latest/#instalation


## PyCharm

### 설치 : python IDE 툴
https://www.jetbrains.com/pycharm/

### PyCharm virtualenv 설정
virtualenv 생성
~~~~
File > Settings  
Project Interpreter > ...  
Create VirtualEnv
~~~~
|설정명|설정내용|
|---|---|
|Name|가상환경이름|
|Location|가상환경생성경로|
|Base Interpreter|사용할 Python 버전|

virtualenv 생성후 하단의 + 버튼을 이용하여 Djnago 설치


### 프로젝트 생성
~~~~
cli 환경에서 파이썬 프로젝트 위치로 이동해서 django-admin startproject jangoproject 실행
PyCharm 종료/실행 > Create New Project  
Location 은 위 cli 로 생성한 프로젝트 선택
virtualenv 로 생성했던 Interpreter 선택
~~~~




*참조 : http://pythonstudy.xyz/python/article/302-%EA%B0%80%EC%83%81-%ED%99%98%EA%B2%BD
