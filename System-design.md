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
- **Lecturer** \
  The lecturer has full access to all of the functionality that the system provides.

The diagram below details the functions that are available for each role.

![Use Case Diagram](https://github.com/KingVukosi/wits-overflow/blob/pre/assets/images/Use_case_diagram.png)

## System Security

We decided to use Firebase to handle the authentication flow for the system, since the requirement is that we use Google authentication and Firebase simplifies the authentication flow (and also provides our database storage function, so we get the added benefit of minimizing reliance on third-party providers).

The authentication flow is detailed below:

![Authentication Flow](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/Auth%20Flow.png)

### Below is a link to Class Diagram for Wits overflow
[class diagram](https://plantuml-server.kkeisuke.dev/svg/tLnRSzis5dxNh-3ugJkxsX-WyTXrdAJrj6wtaNVpo859IEQ455K2jADD-z_tu4O2l08WTUbc9fFm49Tp_N1m0EfxGb51oonT44o37SemsQC8h_4U5OZcHR1QBHPHYWW9hjuIIiBy5HURD7zRhJPvaP7L2kt86ov272SqPAH_nZ3WQdN7oH-0-X68Ly6tHH3yVKsBPBSDVYyneKc-UuWreXZ783tdyG4Ub_4164kY8Dma1VJC2snGKKbVMA_Gd7DD4SL1L63uX___kxyj_bmihZPfIIakLYjIHAlLMn9lCGKvDWK8_vONNwG0lCkcJ3_p1bV1zH_BvJGT-2coIogXpkKFQVwCqf_muRfwSnFmla1Z6dd2Nodh2CgyptUqoDCK5rojzIDhzvpdQP2GToNXtHxH_bgOu1-1rFBDRMKrrk8pIF2h5E0zeYXuQn1OezSyYODabr2bVKK3VR8s6eMKprb2XQI2BDGUF9T96al3pQ2sdDdGqW6wj7jrT2xO2EWvnI45sybHEiqu8okDSKgQf8Inf57360mcHseQ_yejfhn2gPFxaO1I3XlACQCyo_3E6FOtsKICVYyQk0EMDKBrpdT2i9gabkag7z61BRGvGrPt2y6d2rOU1_ga6XonRmvrJuR483WNUzEnSZOEBmb2Pn3ACSnxeMC4IZrnyyo0EIojl-hwf9mH4Wr4F0FYVInfMU1hzk9cIjBdfSMZ9N-pSpC_iDcpTCb8PYE5RVmDf3rsUQ0pU9qvtRCKU8B-UYKzMbBtbqxQt3HuVFIQZvyPySk3gOj4C2SvR6EmkKjM0vfbDrkWwjpiXiqnpm5TetBwAgnREWdwtU124vfY4rriKMWq8xE2AIE7QaEJ2M1BepMNNudi2rksEZmHG3YnSv7GO2b1duyJY4MyWm5VyWo7uacEz2DGrfnWv36tGPR7POeTiA4UwHJnRoVI98NeWIvZvEU4qEkk6BsfevImzie-wpBBK95W4XGu0W2_YsZocj334thkRhP1htbP91IJtYRPuLyveUgzTzuo7jOkMkgAdSh2bHyJBiIXWT6LQ5Upit2Uy7NWUjH3HHo6bNUPmptojqgHf2EIPI2xxKSwXprfMFk8FL6N0rBBB8blFi8qHp4ebYcg7mzCED2Rs638Vt80W6R7uNdkm7PvuJMRs1yJDpGPIojSy6M2NMO9-e3zcJVo_KKQzU9TJfDD4Y7UKmxuYqxJKS0wv3j6E6d0sqhbfPvUwJm2snZVDcQMF4925CSw9oB_hbufTp2O7Imo-8USevOkS6rras3KRVQGKuLreg97Aqktgbp59xRQ0vmqjDn4cwAfFadji-W8ib-2YMZ9jDdV-3O8PUlHTWADYIKFidNDWzeJXGIdEA8ulkVpYfogv-Lz7dVtVTJoiPwNik_yvGKhg6hwRu-R2zZYKNWGG2PGz1MbIMnK4De8fvE5w49fRRfGY5vNnQtYgpyAUhdoaQeMCp1rMG3j8ySe-6ZdFR4yysdaLlMfJomJswvTKU9rFdDIs9uWwWngD6MMoXijJrfiYBJTHkCmnxkKqLllN4ei23aOA8a4iQE1hBAJtWQIT_rzieEN4KgZCWL--CRD6ORShN61uUuinAYJ4eoAw2M4o2nJsXXhpTzz4g-y3Z6-u0E865TUA-nL-wceIXq4cRjhQ4nwKYomLyKahNP8A2FVAdCG2O1Iu2EYqSjF-F0PjAmlx22kCSqiAxcpL1SOGQuoZ9iwsUx2fB7she7uOEnZmB4rscdzUfH3Fo7R4bL-t7AfMKreoSoeLEizl7zfw8NJ3CjD50TsESJEKAFyZ4f4SRPdIwGvnfEadaSgAvv69Ii9Bi3eczmSvjz0VW2gLyd0x7pIcBGJnrShNP8vh35gzMQZY-i7B07xlRecKUwe8Y9vSLKZiTCrThXM4TL5VLuy_mMqrY9-o52IrejRGbWmm-jVIpw0ifoHTNxAIuglgmGvBDZpKwx3m2oBdfEABt31S-6_rz_ursdxfX1el--GuMw_FnN4kBBL9vyq4ND6s9h8qgRwUimW2ic-mSn0-RFQ5Nq4e7b61CCaDzpN4fGc_yMAp9skrObPuFOc8DnZWTMN7_9yc_OqbdTreIq4HQF9UeUYB-zG4KGbe5sc7eNA1oN6NoEyrukxm9Dve_F3LyZRpMrzXC2dk3L5dmW0ThNwe8RgCPRZZ2ECCrH7Mrnbvn7eQ2reFIQIPS2R000-7jBn6mEleGOnUAPQ7GQPT3WS-wRZdBviLKIrQjspqbR4rFK9Rt21Tn6sEHsrxrRNUnqwQSLV-qxrFGotVWpIY6wVPMjL2mdq0JE9Yacr18YmD0eQGqNg3ORT5GjJMPCG7NdSiiNelYo0JSgUBOUybMEQ7gyLD3n7yEsjYZ6J9fyuI5lwpWl7cZNOibLazUcUJJ_pkfsjxQl3OtUNyUpQEBHsw_mph9frpTUnipWTy6BNGpqVLUntS_i-ZqhcL2DGS1Cq3pnCg8QthOcqhF0rRv9bxogjP2tqJsE6FMslLToDM-dstOoGikripo4xEx5lpQrLDU_8ajqNEfuXHsbUnlNk3588ao1xMwy8ud99C1TxanFudhIWIdTbvTRuVGABJvsJZbzb63eDU5KtdFYs2aKiyy9nQ_Vrq2QzJmZipWzgi_QKPC0EolPoluVZEzh1x5rhk5lkSDsqlZd4UpN5W7ZoBh_b7IxLkhx3vVY35dtr0JSZT_b_o2eXR4c3VHfiZZOemdA3H9LILDL4FL_DMvSOPjhHdtLzIQ-s-gAe_WXysdT2qGlQRN7DHDbxlqTkKE5lktNtE-rKogA8OAMWowaPsB0xwWigpYeC5u_I4OuOpjLE2O0eheuPUG2hXrEK-4OLuQf1atjTZ-eqBOK7NLvs6U8TI9Jlm3bfSm-aVPKYBu6yv6-F04Dc7k_WtICCTzpbWEGT5x0POzNXhpGKN6fNEGJtCtlrC9kUZcqksx6vfZMMwdePbMEfHSvVrnKNvrbNHajqOtoFQdtBQsAXElCnF4NKoqJ5LtgCF6jhlpbfw3ioFKa9VR8QjswhYlh3xdW7TDFO7LM2oZ8RztAKHRwfyuSgw-tAclczlk7Gv2vY9hYTIN5l3ZqzwNMxGZYSlJfWouY6vuEOAGoSDbEo1xXXtgszU_3phOF59h7fuPs-ozE7giX1qPRORYK7sg3wqbbtE4amUa7aJkv5tNvrn5bPbxueMienZ_EmR_-SpiTjodcyoM_wGKFOclMaIw_zPv2UIksHh-yZ5wkjxF_T9swMb_tc-kB6ssONkFTs567KZKaIup0k49YckleLu_USuFp9YDl77TEobED0xg0wB9IfhfwXpIPFuyPbEa5it7wG6QQ35rlEul9JD2eDEPfMRJWULQz-LyKOgBwiegjuQU6A-kTBDisrW-oM0S-Ib3lenCiXvfhtKlDoUpb6tLF-H-j_ZuhOpCdTZrGwDfnpx22j7QnFgajFddluThIY_Z6hKKfGl-m0_A1jmsILi9DKtJNrNqlf7H9Og5z7X4PCwgXmOgotIDFD1U48ME-XcvcmTswEBYCjSUT-iLXyZtTncQN_0m00.svg)


## System Workflow

### Asking and Answering Questions

Each user of the system (except a moderator) is able to post questions, reply to other user's questions, add comments to posts, vote on questions and answers and mark answers as answered.  The diagram below lists the basic sequence in which such events can occur.

![Asking and Answering Questions](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/Asking%20and%20Answering%20Questions.png)

The diagram below details the basic workflow that a user (student) will follow when navigating the application functions.

![Moderation Workflow](https://github.com/gltch/wits-overflow/blob/system-design/assets/images/Student%20Workflow.png)

The diagrams in the following image illustrate the activities of the core functionality of the web-app on the left is an activity diagram for users creating/taking a quizz and on the right is for a user posting/answering a question i.e "User" constitutes a teacher and/or student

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