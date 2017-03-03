## 가상환경(Virtual Environment)
- Lightweight
- Self-contained
- 개발머신안에 여러개의 가상환경을 만들고 각 가상환경에서 다른 파이썬 버전이나 패키지를 독립적으로 설치 사용할수 있다.

### 가상환경 만들기
$ pyvenv ~/venv1

오류 발생시 Version 명시해서 실행함

$ pyvenv-3.5 --without-pip venv

### 가상환경 실행
. ~/venv1/bin/activate

## Django 설치
가상환경을 실행한 상태에서 pip 패키지 매니저를 이용해 설치한다.

(venv1) $ pip install django

특정버전 설치시

(venv1) $ pip install django==1.10.5

## Django 삭제
설치 여부 확인 한 후

pip freeze |grep Django

pip uninstall Django

## Django 프로젝트
### 프로젝트 실행
(venv1) $ mkdir pysrc

(venv1) $ cd pysrc

(venv1) $ django-admin startproject myweb

![](http://pythonstudy.xyz/images/django/django-new-project.png)

## Django 서버 실행
(venv1) $ ./manage.py runserver

http://127.0.0.1:8000 로 접속하여 확인

다른 포트 사용시

(venv1) $ ./manage.py runserver 8080

### Django 서버 실행 오류
다음과 같이 실행 오류가 발생하는 경우 

(venv) (/Users/1500136/anaconda) bash-3.2$ ./manage.py runserver

ImportError: No module named 'django'

~/venv1/pyvenv.cfg 파일에 property 항목 중 include-system-site-packages = false 인지 확인하여 true 로 변경할 것

## Django App
- 하나의 Django 프로젝트는 여려개의 App 으로 모듈화되어 구성된다
- 잘 모듈화 된 App 은 여러 웹 프로젝트에서 쉽게 재사용이 가능하다
- App 은 Model, View, Template, URL 맵핑 등을 독자적으로 가지고 있다.

### Django App 생성
(venv1) $ ./manage.py startapp home
![](http://pythonstudy.xyz/images/django/django-create-app.png)

### Django App 사용
home/views.py 파일에 index 추가

> from django.shortcuts import render

> from django.http import HttpResponse

> def index(request):

>    return HttpResponse("Hello, World!")

myweb 폴더에 home App 설정 및 urls.py 설정
![](http://pythonstudy.xyz/images/django/settings-for-app.png)

![](http://pythonstudy.xyz/images/django/urls-for-app.png)

셋탕한 후 http://127.0.0.1:8000/ 로 접근하여 확인


## Static 파일
- 자바스크립트, CSS, 이미지 파일
- 다음과 같이 settings.py 에 추가

> STATICFILES_DIRS = \[

>     os.path.join(BASE_DIR, "static"),

> \]

![](http://pythonstudy.xyz/images/django/static-folder.png)

## Admin
- 접근 URL : http://127.0.0.1:8000/admin/
- Admin 계정 생성

> (venv1) $ ./manage.py createsuperuser

*참조 : http://pythonstudy.xyz/python/article/302-%EA%B0%80%EC%83%81-%ED%99%98%EA%B2%BD
