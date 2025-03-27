# Features
The Project Management System is a private platform designed specifically for internal use by a company to manage its projects and client relationships. The system enables the company to oversee and assign projects to its client companies, track tasks, and manage users within both the company and client organizations.

Key features of the application include:

- **JWT Authentication**: Secure user login and registration using JSON Web Tokens (JWT) to protect sessions and REST API routes, and ensure that only authorized users can access the system.

- **Project and Task Management**: The company can create and manage projects, assign tasks to users, and track progress. Projects are assigned to client companies based on their purchases, and the status of tasks can be updated (e.g., "In Progress", "Completed").

- **Dashboard**: The dashboard provides an overview of all relevant activities, showing urgent tasks, recent comments, assigned tasks/projects, and an interactive calendar to track deadlines and key events.

- **Client Management**: The company has multiple client companies, each of which can be assigned projects. Clients have their own page to view, comment on, and manage the projects assigned to them. They can also make limited edits to tasks.

- **Task Time Tracker**: Each task includes a time tracker, which logs the amount of time spent on it by each worker. This feature helps to monitor the efficiency of teams and provides transparency on time spent for each task.

- **User Roles and Permissions**: Different roles (admin, user, client) are available, each with different levels of access. Admins can manage users, projects, and system settings, employees can manage tasks assigned to them, while clients have even more limited access.

- **Settings Page**: Admins have the ability to configure system settings, such as SMTP for email notifications and JWT settings for authentication management.

---
# Technologies Used

Here’s the stack that made everything work:

- **Spring Boot**: A Java-based framework for building RESTful APIs and backend services. It was perfect for quickly setting up the backend and managing API requests.
- **React**: A popular JavaScript library for building dynamic user interfaces. I used it to create a fast, responsive frontend.
- **TypeScript**: A superset of JavaScript that adds static typing, which helped catch errors early and made the code more maintainable.
- **JWT Authentication**: Secure user authentication with JSON Web Tokens (JWT) to handle user login and session management.
- **Spring Data JPA**: A framework that simplifies database operations using Java Persistence API (JPA).
- **MySQL**: A relational database to store project, task, and user data.
- **Axios**: A promise-based HTTP client for making requests from the React frontend to the backend.
