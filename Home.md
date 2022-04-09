Welcome to the JobSearchProject wiki!

<a href="https://phucnguyentestsite.atlassian.net/jira/software/projects/JOB/boards/2/reports/burndown">Jira</a>

<a href="https://www.figma.com/file/c5UUZwo1N7T2bjZqIrdXyP/JobSearchProject?node-id=0%3A1">Figma Mock-up</a>
## INTRODUCTION
The JobSearch project is developed for the final presentation of the _Tools & Environment for Software Development_ course.

This project is developed by a group of three members from _18DTHQA2_ in _Ho Chi Minh Hutech University of Technology_:
- <strong> Nguyễn Tấn Phúc</strong> - 1811063087
- <strong> Ngô Minh Khỏe</strong> - 1811062612
- <strong> Nguyễn TIến Đạt</strong> - 1811062910

The project is about <strong> job searching </strong>. Users can visit the website to search for jobs that are suitable for them.
## REQUIREMENTS
**Employee**

- Each employee will have a unique id, first name, last name, phone, and an account.
- An employee's account will have a unique id, a unique email that served as the account's username, and password.
- Employee can register an account and log in using their accounts.
- Employee can search for jobs based on the city and the level.
- Employee can view the details for each job.

**Post**

- Each post for job will have a unique id, a unique email, position, salary, the end date of the post, the name of the company, logo, job's description, job's requirements, location, industry, level, and city.
## IMPLEMENTATION
**HOMEPAGE**

**1. Header: The header will be a navigation bar**
- A nav-item that leads to homepage.
- A nav-item that leads to search page.
- A nav-item that leads to login page.

**2. Content**
- A slider that show some recruitment stock images.
- A list of available jobs.

**3. Footer**
- A button that leads back to the top of the website.
- Contact information: phone, email, Facebook, etc.

**LOGIN PAGE**

- A button that leads back to homepage.
- A container with two input fields username and password.
- A button to login.
- A button that leads to registration page.

**REGISTRATION PAGE**

- A button that leads back to homepage.
- A container with six input fields: first name, last name, email, phone, password, and confirm password.
- A button to register.

**SEARCH PAGE**

**1. Header/Footer: Same as Homepage**

**2. Content**
- A form that contains input field for user to enter title in order to search, a drop down list for city, a drop down list for level, and a button to search.
- A container that displays the list of available jobs. The information of each job is inside a container, that includes: due date, company's logo, company's name, position, city, and salary.

**JOB DETAILS PAGE**

**1. Header/Footer: Same as Homepage**

**2. Content**
- A container with the summarized information of the job: Company's logo, company's name, position, level, city, and salary.
- A container with the details information of the job: address, job's requirements, and job's description.
