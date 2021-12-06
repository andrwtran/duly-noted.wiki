Feature List: 

Hosted on Heroku

* https://duly-noted-sp.herokuapp.com/

Signup, log in, demo user

* New users can sign up
* Existing users can log in
* Demo login button to try out all features without an account.

Notes

* Restricted to logged in users
* Create a new note
* Edit a note
* Delete a note
* Browse other notes

Books

* Restricted to logged in users
* Create a new book to hold user's notes
* Edit name of a book and notes in that book
* Delete book (and all notes in it)
* Browse a list of user's books

--------------------------------------------

Database Schema:

`Books`
| id  | int |
| ------------- | ------------- |
| book_name  | varchar  |
| userId | int |

`userId` references `Users` table


-------------------

`Notes`
| id  | int |
| ------------- | ------------- |
| note_name  | varchar  |
| note_txt  | text  |
| bookId  | int  |

`bookId` references `Books` table 

-------------------

`Users`
| id  | int |
| ------------- | ------------- |
| first_name  | varchar  |
| last_name  | varchar  |
| email | email |
| hashedPassword | hashedPassword |
