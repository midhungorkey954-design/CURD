# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM
    <html>
        <head>
            <title> calculate </title>
            <style>
                h1{
                    text-align:center;
                }
                label{
                    height:25px;
                    width:25px;
                    
                }
                body{
                    display:flex;
                    justify-content:center;
                }
            </style>
        </head>
        <body>
            <form method="POST">
                {% csrf_token %}
                <h1> Churn calculation</h1>
                <label>customer at start</label>
                <input type = "number" name = "cstart">
                <br>
                <label> customer lost</label>
                <input type = "number" name ="clost">
                <br>
                <button>calculate</button>
                <h3>cstart value is {{st}}</h3>
                <h3>clost value is {{it}}</h3>
                <h3>churn rate is {{result}}%</h3>
            </form>
        </body>
    </html>


## OUTPUT
<img width="1917" height="960" alt="image" src="https://github.com/user-attachments/assets/5669d7c5-5692-4508-8578-c92797906559" />



## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


