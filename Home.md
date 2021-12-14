Feature List: 

Hosted on Heroku

* https://duly-noted-sp.herokuapp.com/

Signup, log in, demo user

* New users can sign up
* Existing users can log in
* Demo login button to try out all features without an account

Notes

* Create a new note
* Edit a note
* Delete a note
* Browse a list of notes by book

Books

* Create a new book to hold user's notes
* Edit name of a book and notes in that book
* Delete book (and all notes in it)
* Browse a list of books

Search

* Search for notes

Tags

* Create a new tag to tag user's notes
* Edit the name of a tag
* Remove a tag from a note
* Add a tag to a note
* Browse a list of notes by tag

--------------------------------------------

Database Schema:

`Books`
| id  | integer |
| ------------- | ------------- |
| book_name  | string (50)  |
| userId | integer |

`userId` references `Users` table


-------------------

`Notes`
| id  | integer |
| ------------- | ------------- |
| note_name  | string (50) |
| note_txt  | text  |
| bookId  | integer |

`bookId` references `Books` table 

-------------------

`Users`
| id  | integer |
| ------------- | ------------- |
| username  | string (30), unique |
| email | string (256), unique |
| hashedPassword | string |

-------------------

`Tags`
| id  | integer |
| ------------- | ------------- |
| tag_name | string (30) |

-------------------

`TaggedNotes`
| id  | integer |
| ------------- | ------------- |
| tagId | integer |
| noteId | integer |

`tagId` references `Tags` table
 
`noteId` references `Notes` table 

-------------------
