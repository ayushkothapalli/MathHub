# Math Practice Hub — `mathhub` Web Application

## Requirements Specification and 8-Iteration Development Plan

---

# 1. Project Overview

Students often struggle with mathematics because they do not get enough opportunities to practice different types of problems. Many online math platforms provide practice questions, but students may have difficulty finding questions at the right difficulty level, understanding their mistakes, and tracking their improvement over time.

In this project, I will build `mathhub`, a full-stack, responsive web application that helps students improve their mathematics skills through interactive practice questions, quizzes, explanations, and personalized progress tracking.

The application will allow students to choose mathematical topics, select difficulty levels, complete practice quizzes, receive instant feedback, and monitor their performance through a personal dashboard.

The platform will initially focus on middle-school and early high-school mathematics, with the ability to add more advanced topics in the future.

### Main Goals

- Provide an organized collection of mathematics practice questions.
- Allow students to practice different mathematical topics.
- Offer different difficulty levels for each topic.
- Automatically evaluate answers and provide feedback.
- Explain how to solve problems when students answer incorrectly.
- Track quiz scores and overall performance.
- Help students identify mathematical topics that need improvement.
- Give administrators the ability to manage questions and topics.

The application will be developed using HTML, CSS, JavaScript, PHP, and MySQL.

---

# 2. Technology Stack (Required)

| Layer | Technology |
|---|---|
| Front end | HTML5, CSS3, JavaScript |
| Back end | PHP 8.x |
| Database | MySQL 8.x |
| Database connectivity | PHP PDO with prepared statements |
| Charts | Chart.js |
| Development environment | XAMPP (Apache, PHP, MySQL) |
| Code editor | Visual Studio Code |
| Version control | GitHub |
| Deployment | PHP and MySQL compatible web hosting |

The application will primarily use vanilla JavaScript and PHP without requiring large frameworks.

---

# 3. Computer Science Learning Objectives Addressed

| Learning Objective | Where It Appears in the Project |
|---|---|
| Create structured web pages | All application pages using HTML |
| Design responsive websites | CSS layouts for desktops, tablets, and phones |
| Implement interactive functionality | JavaScript-based quizzes, validation, and feedback |
| Develop server-side applications | PHP registration, authentication, quiz processing, and database operations |
| Design relational databases | MySQL tables for users, questions, topics, and quiz attempts |
| Implement CRUD operations | Creating, reading, updating, and deleting questions and topics |
| Implement user authentication | Registration, login, logout, and PHP sessions |
| Perform mathematical calculations | Quiz scoring, percentages, and progress calculations |
| Visualize data | Charts showing quiz scores and topic performance |
| Apply web security practices | Password hashing, prepared statements, and input validation |
| Test and deploy applications | Testing functionality and deploying the finished website |

---

# 4. Stakeholders and User Roles

The application will support three types of users.

| Role | Description | Permissions |
|---|---|---|
| Visitor | Someone who has not logged in | View the home page, browse topics, view sample questions, and register |
| Student | A registered user | Take quizzes, practice questions, view explanations, save quiz history, and access a personal dashboard |
| Administrator | The person managing the website | Add, edit, delete, and organize questions and mathematical topics; manage the question bank |

### Privacy Considerations

- Only collect information necessary for the application.
- Student accounts should use usernames rather than requiring real names.
- Passwords must never be stored as plain text.
- Students must only be able to access their own quiz history and progress.
- Do not collect home addresses, phone numbers, or unnecessary personal information.
- Use fictional accounts and sample data during development and demonstrations.

---

# 5. Functional Requirements

Requirement IDs will be used to organize development and testing.

## 5.1 Public Website (FR-PUB)

| ID | Requirement |
|---|---|
| FR-PUB-01 | The home page must explain the purpose of Math Practice Hub and provide a clear way to begin practicing mathematics. |
| FR-PUB-02 | The website must display the available mathematics topics and their descriptions. |
| FR-PUB-03 | The website must have consistent navigation, a header, and a footer across all pages. |
| FR-PUB-04 | Visitors must be able to view sample mathematics questions without registering. |
| FR-PUB-05 | The application must provide About and Contact pages. |
| FR-PUB-06 | The home page must display a selection of popular topics and available practice categories. |

## 5.2 Mathematics Topics and Question Selection (FR-TOP)

| ID | Requirement |
|---|---|
| FR-TOP-01 | Students must be able to browse available mathematics topics. |
| FR-TOP-02 | Topics should be organized into categories such as Algebra, Geometry, Arithmetic, and Number Systems. |
| FR-TOP-03 | Each topic must display a description and difficulty levels. |
| FR-TOP-04 | Students must be able to select Easy, Medium, or Hard difficulty levels. |
| FR-TOP-05 | Students must be able to choose the number of questions in a quiz (5, 10, or 15). |
| FR-TOP-06 | The application must select questions randomly from the available question bank. |
| FR-TOP-07 | Only active questions belonging to the selected topic and difficulty may appear in a quiz. |

## 5.3 Practice and Quiz Functionality (FR-QUIZ)

This is the core functionality of Math Practice Hub.

| ID | Requirement |
|---|---|
| FR-QUIZ-01 | Students must be able to start a quiz after selecting a topic and difficulty level. |
| FR-QUIZ-02 | Each quiz must display one question at a time. |
| FR-QUIZ-03 | The application must support multiple-choice questions and numerical-answer questions. |
| FR-QUIZ-04 | Students must be able to submit an answer and move to the next question. |
| FR-QUIZ-05 | Students must be able to navigate between questions before submitting the quiz. |
| FR-QUIZ-06 | The application must validate that an answer has been entered before moving forward when an answer is required. |
| FR-QUIZ-07 | JavaScript may be used for interactive controls and input validation. |
| FR-QUIZ-08 | PHP must evaluate submitted answers on the server rather than trusting client-side scoring. |
| FR-QUIZ-09 | After completing a quiz, students must see their score, number of correct answers, and number of incorrect answers. |
| FR-QUIZ-10 | Students must be able to review each question after completing a quiz. |
| FR-QUIZ-11 | The review page must show the student's answer, the correct answer, and an explanation of the solution. |
| FR-QUIZ-12 | Students must be able to retry a quiz or start another quiz. |
| FR-QUIZ-13 | Question answers must not be exposed to the browser before the student submits the quiz. |

## 5.4 Feedback and Learning Features (FR-FBK)

| ID | Requirement |
|---|---|
| FR-FBK-01 | Every question should contain an explanation of how to solve it. |
| FR-FBK-02 | Students must be able to view explanations after submitting their answers. |
| FR-FBK-03 | Questions may contain an optional hint. |
| FR-FBK-04 | The application must clearly identify correct and incorrect answers. |
| FR-FBK-05 | Students must be able to review their mistakes after completing a quiz. |
| FR-FBK-06 | Feedback should use clear language appropriate for middle-school and high-school students. |

## 5.5 Student Accounts and Authentication (FR-AUTH)

| ID | Requirement |
|---|---|
| FR-AUTH-01 | Students must be able to register using a username and password. |
| FR-AUTH-02 | Students must be able to log in and log out. |
| FR-AUTH-03 | PHP sessions must be used to maintain authenticated users. |
| FR-AUTH-04 | Passwords must be securely stored using PHP `password_hash()`. |
| FR-AUTH-05 | Passwords must be checked using PHP `password_verify()`. |
| FR-AUTH-06 | The application must prevent multiple accounts from using the same username. |
| FR-AUTH-07 | Registration and login forms must validate user input on both the client and server sides. |
| FR-AUTH-08 | Students must be able to change their passwords. |
| FR-AUTH-09 | Protected pages must redirect visitors to the login page. |
| FR-AUTH-10 | Students must not be able to access or modify another student's records. |

## 5.6 Student Dashboard and Progress Tracking (FR-PROG)

| ID | Requirement |
|---|---|
| FR-PROG-01 | Every registered student must have a personal dashboard. |
| FR-PROG-02 | The dashboard must display the total number of quizzes completed. |
| FR-PROG-03 | The dashboard must display the student's overall average score. |
| FR-PROG-04 | Students must be able to view their previous quiz attempts. |
| FR-PROG-05 | Each quiz attempt must display the topic, difficulty, score, and completion date. |
| FR-PROG-06 | Students must be able to view their performance by mathematical topic. |
| FR-PROG-07 | The dashboard should identify topics where a student's accuracy is lower. |
| FR-PROG-08 | Students must be able to open a previous quiz and review their answers. |

## 5.7 Question and Topic Management (FR-ADM)

| ID | Requirement |
|---|---|
| FR-ADM-01 | Administrators must be able to add new mathematics questions. |
| FR-ADM-02 | Administrators must be able to view all questions in the database. |
| FR-ADM-03 | Administrators must be able to edit existing questions. |
| FR-ADM-04 | Administrators must be able to delete or deactivate questions. |
| FR-ADM-05 | Administrators must be able to assign a question to a mathematical topic. |
| FR-ADM-06 | Administrators must be able to assign a difficulty level to each question. |
| FR-ADM-07 | Administrators must provide the correct answer when creating a question. |
| FR-ADM-08 | Administrators must provide an explanation for each question. |
| FR-ADM-09 | Administrators must be able to create and manage mathematical topics. |
| FR-ADM-10 | The application must validate question information before saving it. |
| FR-ADM-11 | Only authenticated administrators may access question and topic management pages. |

## 5.8 Statistics and Visualizations (FR-DASH)

| ID | Requirement |
|---|---|
| FR-DASH-01 | The student dashboard should display a chart of quiz scores over time. |
| FR-DASH-02 | The dashboard should display performance by mathematical topic. |
| FR-DASH-03 | Summary cards should display quizzes completed, average score, and total questions answered. |
| FR-DASH-04 | Charts must use actual data retrieved from the MySQL database. |

---

# 6. Data Requirements

## 6.1 Mathematics Question Fields

Each question must contain the following information.

| Database Field | Description |
|---|---|
| question_id | Unique question identifier |
| topic_id | Topic associated with the question |
| question_text | Actual mathematics question |
| question_type | Multiple choice or numerical answer |
| difficulty | Easy, Medium, or Hard |
| hint | Optional hint for the student |
| explanation | Detailed explanation of the solution |
| correct_answer | Correct numerical answer, where applicable |
| answer_tolerance | Optional acceptable numerical difference |
| points | Points awarded for answering correctly |
| status | Active or inactive |
| created_at | Date the question was created |

For multiple-choice questions, answer options and the correct option will be stored in a separate table.

## 6.2 Minimum Database Tables

The application will use the following MySQL tables:

| Table | Purpose |
|---|---|
| `users` | Stores student and administrator accounts |
| `topics` | Stores mathematics topics and categories |
| `questions` | Stores questions, answers, hints, and explanations |
| `question_choices` | Stores multiple-choice answer options |
| `quiz_attempts` | Stores each quiz attempt and its overall score |
| `attempt_answers` | Stores individual student answers and evaluation results |

### Suggested Database Relationships

- One user can complete multiple quizzes.
- One topic can contain multiple questions.
- One question can have multiple answer choices.
- One student can have multiple quiz attempts.
- One quiz attempt can contain multiple submitted answers.
- Each submitted answer is associated with one question.

### Important Database Constraints

- Every user must have a unique user ID and username.
- Every question must belong to a valid topic.
- Every answer record must belong to a valid quiz attempt.
- A quiz attempt must belong to a valid user.
- Deleting a topic must not accidentally destroy quiz history.
- Appropriate foreign keys and indexes must be used.
- The database must use `utf8mb4` encoding.

The database structure must be provided as a SQL file that can be imported into MySQL.

---

# 7. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-01 Responsive Design | The website must work on phones, tablets, and desktop computers. |
| NFR-02 Security | Use PHP PDO prepared statements, password hashing, session management, and server-side input validation. |
| NFR-03 Privacy | Collect only the minimum information required for student accounts and progress tracking. |
| NFR-04 Accessibility | All forms must have labels, buttons must be understandable, and the website must support keyboard navigation. |
| NFR-05 Performance | Normal page loads and quiz submissions should complete within a reasonable time. |
| NFR-06 Usability | The website must have simple navigation and clear instructions suitable for middle-school students. |
| NFR-07 Maintainability | PHP code should be organized into reusable files and functions. |
| NFR-08 Data Integrity | Quiz results must be saved accurately and associated with the correct student. |
| NFR-09 Compatibility | The application must work on modern versions of Chrome, Edge, and Firefox. |
| NFR-10 Reliability | The application must handle invalid input and database errors without crashing. |

### Security Requirements

- Use `password_hash()` and `password_verify()` for passwords.
- Use PDO prepared statements for all database queries.
- Use `htmlspecialchars()` when displaying user-submitted content.
- Use CSRF tokens for forms that change database information.
- Regenerate session IDs after successful login.
- Check user permissions on the server for every protected action.
- Never expose correct answers in JavaScript or public page source before quiz submission.
- Keep database credentials outside the public GitHub repository.

---

# 8. Iteration Plan (8 Development Iterations)

Each iteration will produce a working part of the application. Development will follow a step-by-step approach, beginning with the website structure and database before adding the more advanced functionality.

## Iteration 1 — Project Setup and Website Design

**Goal:** Establish the project structure and plan the main pages.

Tasks:

- Create a GitHub repository for the project.
- Install and configure XAMPP.
- Set up Apache and MySQL.
- Create the project folder structure.
- Design the home page and navigation menu.
- Create wireframes for the Home, Topics, Quiz, Results, Login, and Dashboard pages.
- Design the basic website layout using HTML and CSS.
- Select the initial mathematics topics.

Deliverables:

- Working local development environment.
- GitHub repository.
- Project folder structure.
- Initial wireframes.
- Static home page.

Requirements: FR-PUB-01, FR-PUB-03, NFR-01.

---

## Iteration 2 — Database Design and Website Foundation

**Goal:** Create the MySQL database and connect it to PHP.

Tasks:

- Design the database structure.
- Create the `users`, `topics`, `questions`, `question_choices`, `quiz_attempts`, and `attempt_answers` tables.
- Set up database connections using PHP PDO.
- Create reusable PHP files for the header, footer, navigation, and database connection.
- Add sample mathematical topics.
- Insert sample questions into the database.
- Create a page that retrieves and displays topics using PHP and MySQL.

Deliverables:

- Working MySQL database.
- SQL schema file.
- PHP database connection.
- Shared website layout.
- Topics displayed dynamically from the database.

Requirements: FR-TOP-01, FR-TOP-02, Section 6.

---

## Iteration 3 — Mathematics Question Bank and Topic Selection

**Goal:** Build the question bank and allow students to browse mathematical topics.

Tasks:

- Create the topic browsing page.
- Display topics organized into categories.
- Create individual topic pages.
- Implement Easy, Medium, and Hard difficulty options.
- Add multiple-choice and numerical-answer questions.
- Add hints and detailed explanations to questions.
- Allow administrators to insert sample questions into the question bank.
- Retrieve questions dynamically from MySQL.

Initial topics may include:

- Algebra: Linear equations, inequalities, expressions, and quadratics.
- Geometry: Angles, triangles, area, perimeter, and coordinate geometry.
- Arithmetic: Fractions, percentages, decimals, and integers.
- Number Systems: Exponents, radicals, and real numbers.

Deliverables:

- Dynamic topic browsing system.
- Initial question bank.
- Difficulty selection.
- Multiple-choice and numerical questions.

Requirements: FR-TOP-01 through FR-TOP-07, FR-FBK-01.

---

## Iteration 4 — Quiz Engine and Automatic Answer Evaluation

**Goal:** Implement the main quiz functionality.

Tasks:

- Build the quiz selection page.
- Allow students to select topics and difficulty levels.
- Allow students to select 5, 10, or 15 questions.
- Retrieve random questions from the database.
- Display one question at a time.
- Implement answer submission using JavaScript and PHP.
- Validate submitted answers on the server.
- Calculate the final score.
- Display correct and incorrect answers.
- Show explanations after quiz submission.
- Add an option to retry the quiz.

Deliverables:

- Working quiz engine.
- Random question selection.
- Automatic answer evaluation.
- Results page with detailed explanations.

Requirements: FR-QUIZ-01 through FR-QUIZ-13, FR-FBK-01 through FR-FBK-06.

---

## Iteration 5 — User Registration and Authentication

**Goal:** Allow students to create accounts and securely access their information.

Tasks:

- Build the registration page.
- Build the login and logout functionality.
- Implement PHP sessions.
- Securely hash and verify passwords.
- Prevent duplicate usernames.
- Add server-side form validation.
- Create protected pages for logged-in users.
- Implement administrator and student permissions.
- Add password change functionality.

Deliverables:

- Working registration system.
- Login and logout.
- Secure user authentication.
- Role-based access.
- Protected student pages.

Requirements: FR-AUTH-01 through FR-AUTH-10.

---

## Iteration 6 — Student Dashboard and Progress Tracking

**Goal:** Allow students to track their mathematics practice and improvement.

Tasks:

- Save every completed quiz in the database.
- Save individual answers for each quiz.
- Build the student dashboard.
- Display the total number of completed quizzes.
- Calculate the student's overall average score.
- Display previous quiz attempts.
- Display quiz results by topic.
- Identify topics where students have lower accuracy.
- Allow students to review previous quizzes.

Deliverables:

- Personal student dashboard.
- Quiz history.
- Topic-wise performance tracking.
- Saved quiz results.
- Previous answer review.

Requirements: FR-PROG-01 through FR-PROG-08.

---

## Iteration 7 — Administrator Dashboard and Statistics

**Goal:** Allow administrators to maintain the question bank and view application statistics.

Tasks:

- Build the administrator dashboard.
- Implement question creation, viewing, editing, and deletion.
- Implement topic management.
- Add validation for questions and answer choices.
- Ensure that each multiple-choice question has exactly one correct option.
- Add Chart.js visualizations for student performance.
- Display quiz score trends over time.
- Display topic-wise performance charts.
- Test administrator permissions.

Deliverables:

- Administrator dashboard.
- Complete question management functionality.
- Topic management.
- Working performance charts.

Requirements: FR-ADM-01 through FR-ADM-11, FR-DASH-01 through FR-DASH-04.

---

## Iteration 8 — Testing, Security, Deployment, and Final Presentation

**Goal:** Make sure the application works correctly and is ready for demonstration.

Tasks:

- Test registration, login, and logout.
- Test all mathematics topics and difficulty levels.
- Test random question selection.
- Verify that quiz scores are calculated correctly.
- Test multiple-choice and numerical-answer questions.
- Verify that quiz attempts are saved correctly.
- Test student and administrator permissions.
- Check that students cannot access other students' records.
- Test the website on desktop and mobile devices.
- Check form validation and error handling.
- Review the security of PHP and MySQL operations.
- Fix identified bugs.
- Deploy the application to a PHP/MySQL-compatible hosting environment.
- Prepare the final project documentation and demonstration.

Deliverables:

- Completed and tested application.
- Working deployed website.
- Final database SQL file.
- GitHub repository with source code.
- Final screenshots.
- Project documentation.
- Final project presentation and demonstration.

Requirements: All functional and non-functional requirements.

---

# 9. Iteration Summary

| Iteration | Focus | Main Outcome |
|---|---|---|
| 1 | Setup and Design | Project structure and static website |
| 2 | Database Foundation | Connected PHP and MySQL database |
| 3 | Question Bank | Mathematics topics and questions |
| 4 | Quiz Engine | Interactive quizzes and answer evaluation |
| 5 | Authentication | Student registration and login |
| 6 | Progress Tracking | Student dashboard and quiz history |
| 7 | Administration and Statistics | Question management and charts |
| 8 | Testing and Deployment | Finished application and final presentation |

---

# 10. Final Project Deliverables

At the end of development, the project should include:

1. A fully functional Math Practice Hub website.
2. A responsive user interface built using HTML, CSS, and JavaScript.
3. A PHP backend handling authentication, quiz processing, and database operations.
4. A MySQL database containing users, topics, questions, and quiz results.
5. A working mathematics question bank.
6. An interactive quiz system with automatic scoring.
7. Detailed explanations for practice questions.
8. A student dashboard with performance statistics.
9. An administrator dashboard for question management.
10. A GitHub repository containing the source code and SQL scripts.
11. A deployed website.
12. Project documentation and a final demonstration.

---

# 11. Future Enhancements (Outside Initial Scope)

The following features may be considered after the main application is completed:

- Timed mathematics competitions.
- Additional advanced mathematics topics.
- A bookmark feature for saving difficult questions.
- Printable quiz reports.
- Custom quiz creation.
- A question-of-the-day feature.
- Achievement badges for completing topics.
- A larger question bank covering additional grade levels.

These enhancements are optional and should not delay completion of the main project.

---

## Project Information

- **Project Name:** Math Practice Hub
- **Application Folder:** `mathhub`
- **Project Type:** Full-Stack Web Application
- **Target Audience:** Middle-School and High-School Students
- **Technology Stack:** HTML, CSS, JavaScript, PHP, MySQL
- **Development Environment:** XAMPP and Visual Studio Code

**Project Objective:** To develop an interactive mathematics learning platform that allows students to practice mathematics, receive immediate feedback, understand their mistakes, and monitor their academic progress.
