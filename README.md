# Ex02 Django ORM Web Application
# Date: 06/12/2026
# AIM
To develop a Django application to store and retrieve data from a bank loan database using Object Relational Mapping(ORM).

# DESIGN STEPS
## STEP 1:
Clone the problem from GitHub

## STEP 2:
Create a new app in Django project

## STEP 3:
Enter the code for admin.py and models.py

## STEP 4:
Execute Django admin and create details for 10 cars

# PROGRAM
```
models.py
from django.db import models
from django.contrib import admin
class zepto(models.Model):
    Name=models.CharField(max_length=10)
    DoO=models.DateField(primary_key=True)
    Email=models.EmailField()
    Address=models.TextField()
    ordernumber=models.IntegerField()
    phonenumber=models.IntegerField()
    productreview=models.CharField(max_length=10)
    productnumber=models.IntegerField()
class zeptoAdmin(admin.ModelAdmin):
    list_display=["Name","DoO","Email","Address","ordernumber","phonenumber","productreview","productnumber"]

admin.py
from django.contrib import admin
from .models import zepto,zeptoAdmin
admin.site.register(zepto,zeptoAdmin)
```
# OUTPUT
![alt text](<Screenshot (10).png>)
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b0b16d2e-3507-47a1-9a7b-18d500c2ce07" />

# RESULT
Thus the program for creating a database using ORM hass been executed successfully
