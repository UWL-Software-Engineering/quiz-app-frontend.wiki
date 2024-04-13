## Overview

This document serves to detail the development process of a Quiz Application, outlining the key functionalities, Epics, User Stories, and their respective Acceptance Criteria. Our goal is to create an engaging, secure, and user-friendly application that allows users to register, login, and participate in quizzes.

## Epics, User Stories and Acceptance Criteria 

| Epic                  | User Story                                                           | Acceptance Criteria                                             |
|-----------------------|----------------------------------------------------------------------|-----------------------------------------------------------------|
| **User Registration** | **US1:** As a new user, I want to register so that I can create a personal account. | - The registration form is accessible from the home page.<br>- The form must include fields for username, email, and password.<br>- The form validates email format and password strength.<br>- Users receive a confirmation email after registering.<br>- Users can log in immediately after registration without needing to confirm their email. |
| **User Login**        | **US2:** As a registered user, I want to log in so that I can access my personal dashboard. | - The login form is accessible from the home page.<br>- Users can log in using either email or username.<br>- The system displays a friendly error message on incorrect username/password.<br>- Successful login redirects to the user's dashboard.<br>- The system supports a "Forgot password" feature. |
| **Quiz Participation**| **US3:** As a logged-in user, I want to participate in quizzes to test my knowledge. | - Users can view a list of available quizzes from the dashboard.<br>- Each quiz provides its duration and a brief description before starting.<br>- Users can resume paused quizzes.<br>- On completion, users can view their results immediately. |
| **User Management**   | **US4:** As an admin, I want to manage user accounts so that I can ensure user data integrity. | - Admins can access a user management panel.<br>- Admins can deactivate or delete user accounts.<br>- Admins can reset user passwords.<br>- System logs all admin actions for audit purposes. |

## Notes

- **Security Considerations:** Proper authentication and authorization checks must be implemented for all user actions.
- **Usability Goals:** The application should be intuitive and accessible, with clear instructions and feedback for the user at each step.
