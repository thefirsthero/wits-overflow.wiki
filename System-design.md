## High-Level System Overview

The high-level requirement for the system was for it to be available as a mobile application (initially on Android and later on iOS) and at a later point as a web application as well.  To facilitate this, we decided to use [Flutter](https://flutter.dev/) for the application, as it facilitated total cross-platform compatibility and will allow us to easily port the application between platoforms as an when required.  For the database storage and authentication flow, we decided to use Firebase, as it simplifies the authentication flow and allows for easy database storage and distribution among the different client applications.

The following diagram details the technology stack we are using.

![Tech Stack](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/Tech%20Stack.png)

The diagram below details the high-level view of the application and technology providers / platforms in use.

![High-Level System Design](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/High-Level%20System%20Overview.png)

The following diagram gives a view on the deployment solution for the applications and database.

![Deployment Diagram](https://github.com/KingVukosi/wits-overflow/blob/pre/assets/diagrams/deployment.jpg)

## Database Design

The main data that needs to be stored are listed below.

### Users

The system will store some user information as required from the system and retrieved from the users google account. 

### Courses and Modules

Provision will be made for the system to store a list of (pre-configured) courses (e.g. Computer Science) and modules (e.g. Software Design) which can later be used to filter the application content (posts).

### Questions, Answers and User Comments

The database will store all of the questions and answers posted by users.  It will also store a collection of comments that can be made on each question and answer.

The following diagram gives a detailed view of all of the data that will be stored as well as the relationships between the different data models.

![Database Design](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/Database%20Diagram.png)

## System Components

The main components that the system requires to function are displayed in the diagram below.  The _Post Viewer_ module caters for the viewing of questions, answers and comments, while the _Post Editor_ module caters for the creation and updating of those items.  For data reading and persistence, the firebase data store provides interfaces for accessing the data and for the authentication flow the firebase authentication component provides interfaces for user authentication and token verificaton.  The _Navigation_ module provides the functionality used for system navigation, whilst the _Course and Module Editor_ modules provide the functionality required for administrators (lecturers) to edit and otherwise maintain the list of courses and underlying modules.  The _Profile Viewer_ module provides for the display of user information

![System Modules and Components](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/System%20Modules%20and%20Components.png)

## User Interaction

The final goal is to have three user roles, each of which can perform different actions depending on the permissions they are granted.  They are:
- **Student** \
  A student is the main user of the application, and is able to perform the most basic functions that the application provides.
- **Moderator** \
  A moderator is there to maintain order in the data that the system stores, and is able to manage other user's posts to ensure that the fair-use policies of the system are adhered to.  A student can also be a moderator.
- **Lecturer** \
  The lecturer has full access to all of the functionality that the system provides.

The diagram below details the functions that are available for each role.

![Use Case Diagram](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/Use%20Case%20Diagram.png)

## System Security

We decided to use Firebase to handle the authentication flow for the system, since the requirement is that we use Google authentication and Firebase simplifies the authentication flow (and also provides our database storage function, so we get the added benefit of minimizing reliance on third-party providers).

The authentication flow is detailed below:

![Authentication Flow](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/Auth%20Flow.png)

## System Workflow

### Asking and Answering Questions

Each user of the system (except a moderator) is able to post questions, reply to other user's questions, add comments to posts, vote on questions and answers and mark answers as answered.  The diagram below lists the basic sequence in which such events can occur.

![Asking and Answering Questions](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/Asking%20and%20Answering%20Questions.png)

The diagram below details the basic workflow that a user (student) will follow when navigating the application functions.

![Moderation Workflow](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/Student%20Workflow.png)

The diagrams in the following image illustrate the activities of the core functionality of the web-app i.e "User" constitutes a teacher and/or student

![Progress View](https://github.com/KingVukosi/wits-overflow/blob/pre/assets/images/ProcessView.drawio.png)

### Moderation

To ensure that the system is used in a conscientious and fair manner, cerain users can be assigned the moderator role, which will allow them to moderate the posts of other users.  This includes being able to warn users when their posts do not adhere to the community standards / policies, temporarily ban or warn users when they do not adhere to the guidelines and delete posts if the posts are offensive or do not adhere to the system guideline.

The diagram below details the basic moderation workflow.

![Moderation Workflow](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/Moderation%20Workflow.png)

## Website UI design

### Login / Welcome Page

When the user accesses the website, if they are not yet authenticated they will be redirected to a welcome screen where they will be introduced to the website and asked to log in.

![Login / Welcome Page](https://github.com/KingVukosi/wits-overflow/blob/main/assets/images/webiste%20login%20UI.png)

### Home Page

The user is then redirected to the home page which provides all navigational tools and displays posts with recent activity, the user's favourites and the user's own posts. From the home page the user can navigate to posted questions, post their own question and to the user's profile page

![Home Page](https://github.com/KingVukosi/wits-overflow/blob/main/assets/images/webiste%20home%20page%20UI.png)

### Question (and Answers) Page

When the user clicks on a question link in the news feed, they are redirected to the questions detail page.  Here they can add or edit a question (if they are the original author of the question) or add answers to the questions (and comments on both).  The user can also upvote / downvote answers made by other users and upvote / downvote the original question if it was a particularly good or bad question. The user can also favourite questions they might find useful.

![Questions and Answers](https://github.com/KingVukosi/wits-overflow/blob/main/assets/images/webiste%20question%20page%20UI.png)

## App UI Design

### Login / Welcome Page

When the user accesses the app, if they are not yet authenticated they will be redirected to a welcome screen where they will be introduced to the application and asked to log in.

![Login / Welcome Page](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/UI%20Design-Log%20in.png)

### Course and Module Favourite Management Page

The first time a user accesses the application they will be redirected to the favourites management screen to set up their favourite courses and modules.  This will allow the application to only display content which is relevant to the particular user.  They can also access this page at a future date to make modifications to their favourites.


![Course and Module Favourites](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/UI%20Design-Favourite%20Management.png)

### Home Page

Finally the user is redirected to the main application page, which displays a list of questions filtered by course and module favorites and sorted (by default) by the number of upvotes the questions have received.  The user then has the option to click on a particular question to open that questions detail page, or to click on a button which will take them to a new empty question page which they can fill in.

![Home Page](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/UI%20Design-Home%20Page.png)

The news feed (home page) will have a simple layout just containing the bare minimum amount of data that the user needs to quickly distinguish between questions.

![News Feed](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/UI%20Design-News%20Feed.png)

### Question (and answers) page

When the user clicks on a question link in the news feed, they are redirected to the questions detail page.  Here they can add or edit a question (if they are the original author of the question) or add answers to the questions (and comments on both).  The user can also upvote / downvote answers made by other users and upvote / downvote the original question if it was a particularly good or bad question.

![Questions and Answers](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/UI%20Design-Question%20Page.png)

### Quiz Page

When the teacher chooses to create a quiz they are redirected to the quiz page. Here they can make a quiz consisting of a title and questions which may be, long answer format or MCQ. They can also publish the quiz by pressing the publish quiz button.

![Quiz Page](https://github.com/KingVukosi/wits-overflow/blob/MbusisoQuizPageDiagam/assets/diagrams/QuizPage.jpg)