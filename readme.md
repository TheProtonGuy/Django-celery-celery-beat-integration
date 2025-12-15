# Django Celery Integration

This tutorial will teach you all you need to know to get started with running and scheduling background tasks with celery & celery beat

### 1. Opening django project

- I am going to assume you have a django project created already
- Open your project in your code editor

### 2. Definition of terms?

- What is celery?
- What is a celery worker?
- What is a message boker?
- ![My animated logo](celery_task.png)
- ![My animated logo](task_processing.png)


### 3. Installing Erlang & RabbitMQ

- Head to https://www.rabbitmq.com/docs and navigate to the download menu
- Select and downlod for what operating system you are using
- Start RabbitMQ

### 4. Setup Celery

- Head to documentation: 

    - Celery setup: https://docs.celeryq.dev/en/stable/django/first-steps-with-django.html

    - Celery RabbitMQ documentation: https://docs.celeryq.dev/en/v5.4.0/getting-started/backends-and-brokers/rabbitmq.html


- Install celery:
    ```bash
    pip install celery
    pip install gevent # for windows users
    ```

- Celery RabbitMQ configuration:
    - Head to your settings.py file and add this:
    ```python
    CELERY_BROKER_URL = 'amqp://guest:guest@localhost:5672//'
    CELERY_BROKER_CONNECTION_RETRY_ON_STARTUP = True
    CELERY_TIMEZONE = "Africa/Lagos"
    CELERY_ENABLE_UTC = False
    CELERY_TASK_TRACK_STARTED = True
    CELERY_TASK_TIME_LIMIT = 30 * 60  # 30 minutes
    ```

### 5. Create a task

- Create a `tasks.py` file in your desired application
- Import required modules:
```python
from celery import shared_task
from django.core.mail import EmailMessage
from django.conf import settings
```

- Create task function (This task should be whatever you wish to perform)
```python
@shared_task
def send_email(full_password_reset_url, email):

    email_body = f'Reset your password using the link below:\n\n\n{full_password_reset_url}'

    email_message = EmailMessage(
        'Reset your password', # email subject
        email_body,
        settings.EMAIL_HOST_USER, # email sender
        [email] # email  receiver 
    )

    email_message.fail_silently = True
    email_message.send()
```

- Import & call task from your django application
    - Import task
    ```python
    from .tasks import send_email
    ```
    
    - Call task:
    ```python
    send_email.delay(full_password_reset_url, email)
    ```

### 6. Run celery
- Make sure django development server is running 

- Go to terminal to run celery:
    - On windows:
    ```bash
    celery -A project_name worker -l info -P gevent
    ```

    - On Mac or Linux:
    ```bash
    celery -A project_name worker -l INFO
    ```

- 

### 7. What is celery beat?

- Install beat:
```bash
pip install django-celery-beat 
```

- Add to `settings.py` installed apps:
```python
'django_celery_beat',
```

- Run migrations
```python
python manage.py migrate
```

### 8. Create a periodic task

- In `tasks.py` create a task function you want to run in intervals
```python
@shared_task
def greet():
    print("Hello, world")
```

- Head to django admin dashboard and select CronTabs under Periodic 
- Create a new Crontab and set the interval
- Click Periodic tasks and create a new periodic task (Make sure enabled is set to false)
- Run celery beat in terminal:
```bash
celery -A project_name beat -l info --scheduler django_celery_beat.schedulers:DatabaseScheduler
```
- Run celery in terminal
- Set task as enabled
- Test