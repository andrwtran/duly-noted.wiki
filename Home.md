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

(BONUS)

Tags

* Create a tag
* Add or remove tags from notes
* Display all notes corresponding to a tag

--------------------------------------------

Database Schema:

`Books`
| id  | int |
| ------------- | ------------- |
| book_name  | string (50)  |
| userId | int |

`userId` references `Users` table


-------------------

`Notes`
| id  | int |
| ------------- | ------------- |
| note_name  | string (50) |
| note_txt  | text  |
| bookId  | int  |

`bookId` references `Books` table 

-------------------

`Users`
| id  | int |
| ------------- | ------------- |
| username  | string (30), unique |
| email | string (256), unique |
| hashedPassword | string |

-------------------

`Tags`
| id  | int |
| ------------- | ------------- |
| tag_name | string (50) |

-------------------

`Tagged_Notes`
| id  | int |
| ------------- | ------------- |
| tag_Id | int  |
| note_Id | int  |

`tagId` references `Tags` table

`noteId` references `Notes` table 
