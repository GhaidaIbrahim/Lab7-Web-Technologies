# Web Technologies - Lab 7: Django Models

**Name:** Ghaida Al-harbi  
**Lab Number:** 7  

## Summary of Work
This lab focused on mastering **Django Models**, performing database operations (CRUD) and complex data filtering without writing raw SQL.

## Key Technical Tasks

### 1. Model Implementation & Migration
* **Schema Design**: Defined the `Book` model with fields for `title`, `author`, `edition`, and `price`.
* **Database Synchronization**: Executed `makemigrations` and `migrate` to translate Python classes into SQLite database tables.

### 2. Data Insertion Techniques
* **Constructor Method**: Practiced creating objects using `mybook = Book(...)` followed by `mybook.save()`.
* **Create Method**: Implemented the streamlined `Book.objects.create()` function for immediate persistence.

### 3. Advanced Querying & Filtering
* **Simple Lookups**: Used `filter(title__icontains='and')` to perform case-insensitive partial string matching.
* **Query Chaining**: Built complex logic by chaining multiple filters (`isnull`, `gte`) and using `exclude()` to refine result sets.
* **Template Integration**: Developed a dynamic `bookList.html` to loop through query results and display them using Django template tags.

## Personal Notes & Key Takeaways
* **Logic Handling**: Learned how to handle "Empty QuerySets" gracefully within templates using `{% if %}` or `len()` checks in views.
* **Debugging**: Gained experience in troubleshooting `TemplateDoesNotExist` errors by aligning folder structures with Django's searching logic.

## Lab Deliverables
* **Source Code**: Updated models, views, and templates for database interaction.
* **Repository**: [GhaidaIbrahim/Lab7-Web-Technologies](https://github.com/GhaidaIbrahim/Lab7-Web-Technologies)

### 5. Quick Start Guide (Terminal)
To run this project on my local machine:
* **Navigate to the Project Root:** `cd ~/Desktop/CS471/bookproject`
* **Activate the Virtual Environment:** `source bin/activate`
* **Enter the Web Application Directory:** `cd bookwebsite`
* **Start the Development Server:** `python3 manage.py runserver`
* **Access the ORM Queries:**
  * Simple Query: `http://127.0.0.1:8000/books/simple/query`
  * Complex Query: `http://127.0.0.1:8000/books/complex/query`
