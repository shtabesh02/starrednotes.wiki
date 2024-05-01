# Welcome to the `StarredNotes` wiki!
StarredNotes functions as an online learning platform where things are explained straight to the point. Its distinct features from other platforms are explained as bellow:
* Courses are a mixture of videos and text. All the steps are explained step by step, and then illustrated within a video.
* Every user can publish their articles. All articles are a mix of videos and text.
* Every user can take note and save their note for later use.
* Every user can bookmark their favorite articles and courses.
* All the users can add their comments bellow the articles.
* All the enrolled users to a course, can add their comments bellow the course.
## The required tables are listed as bellow:
* `Users`: Everyone can create an account and use the content available on NS.
* `Courses`: All instructors can create a course.
* `User_Course` (Course_Enrollments): A joint table between users and courses.
* `Articles`: every user can write and publish their articles.
* `Notes`: every user can write down their notes and save on SN.
* `Roles`: there are three roles: admin, instructor, user.
* `Bookmarks`: everyone can bookmark their favorite articles or courses.
* `ArticlesComments`: every user can add their comments bellow an article.
* `CourseComments`: every enrolled user can add their comments bellow the course.
* `Quizzes`: Every course or article can have a quiz at the end.
* `Questions`: All these questions can be added to the quizzes.
## `StarredNotes` features scope:
* Courses:
  * Users should be able to view all the courses.
  * Users (admin / instructor) should be able to create courses.
  * Users (admin / instructor) should be able to update their course(s).
  * Users (admin / instructor) should be able to delete their course(s).
* Articles:
  * Users should be able to view all the articles.
  * Users should be able to write and publish articles.
  * Users should be able to update their article(s).
  * Users should be able to delete their article(s).
* Notes:
  * Users should be able to view only their own notes.
  * Users should be able to write and save their notes.
  * Users should be able to update their note(s).
  * Users should be able to delete their article(s).
* Quiz:
  * Users should be able to view all the articles/courses with their quizzes.
  * Users should be able to write and publish quizzes along their articles/courses.
  * Users should be able to re-take the quizzes.
* Questions:
  * Users should be able to view all the questions.
  * Users should be able to write and attach the questions to specific quizzes.
  * Users should be able to update the questions.
  * Users should be able to delete the questions.
* Bookmarks:
  * Users should be able to view all their bookmarked articles/courses.
  * Users should be able to add to their bookmarks.
  * Users should be able to delete their article(s).
## User stories:

### Normal user:
* I want to be able to read all the articles, enroll any course, and bookmark my favorite articles or course.
* I want to be able to write down my notes and save them on my profile. So anytime I can refer to this...
* I want to be able to take quizzes and save the result.
### Instructor:
* I want to be able to create my courses and publish them.
* I want to be able to add a quiz for my course or article.
### Admin user
* Admin user has full access to the platform.
