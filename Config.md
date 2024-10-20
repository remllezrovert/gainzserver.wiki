# Home - LibreGainz Server Project

Welcome to the **LibreGainz Server** project documentation! This Wiki provides detailed information about the project structure, configuration files, and various components of the project. Below, you’ll find an overview of the key sections of the codebase.

## Table of Contents

| Item       | Link                                                            |
|------------|-----------------------------------------------------------------|
| Application Configuration | [Go to ApplicationConfiguration.java](ApplicationConfiguration.java) |
| Email Configuration       | [Go to EmailConfiguration.java](EmailConfiguration.java)             |
| JWT Authentication Filter | [Go to JwtAuthenticationFilter.java](JwtAuthenticationFilter.java)   |
| Security Configuration    | [Go to SecurityConfig.java](SecurityConfig.java)                     |

---

Feel free to explore the sections above to get detailed information on each component of the LibreGainz Server project.

| [Home](Home) | [Next Section](ApplicationConfiguration.java) |

## Item 1
[Go to ApplicationConfiguration.java details](ApplicationConfiguration.java)  
- **ApplicationConfiguration** handles the configuration of authentication and security-related beans in your Spring application.  
- It sets up the `UserDetailsService`, which is responsible for loading user data during authentication.  
- The class also defines `BCryptPasswordEncoder` for securely encrypting passwords, and `AuthenticationManager` and `AuthenticationProvider` for managing and validating user authentication.  
- This configuration ensures that user authentication flows smoothly with security protocols in place, relying on `ClientRepo` to interact with stored user data.

---

## Item 2
[Go to EmailConfiguration.java details](EmailConfiguration.java)  
- **EmailConfiguration** manages the configuration for sending emails using `JavaMailSender` in Spring.  
- It sets up an instance of `JavaMailSender`, which is used to send emails through Gmail's SMTP server.  
- This configuration includes SMTP properties like authentication, TLS/STARTTLS, and debug mode.  
- It pulls the username and password for the email account from environment variables or the application's properties file to ensure security and flexibility in different environments.

---

## Item 3
[Go to JwtAuthenticationFilter.java details](JwtAuthenticationFilter.java)  
- **JwtAuthenticationFilter** is a custom filter in your Spring Security configuration that handles JWT (JSON Web Token) authentication.  
- It checks the `Authorization` header of incoming requests for a JWT, extracts the token, and validates it.  
- If the token is valid and the user has not been authenticated yet, the filter retrieves the user details and sets the authentication in the `SecurityContextHolder`.  
- This filter is part of the security chain and is executed once per request, ensuring that users accessing protected resources are properly authenticated via their JWT.

---

## Item 4
[Go to SecurityConfig.java details](SecurityConfig.java)  
- **SecurityConfig** defines the overall security configuration for the application.  
- It disables CSRF protection (since JWT is used for authentication), permits certain requests (such as `/auth/**` for authentication and OPTIONS requests for CORS), and configures stateless session management.  
- The class also integrates the `JwtAuthenticationFilter` into the security filter chain, ensuring that JWT-based authentication is handled before any other security filters like `UsernamePasswordAuthenticationFilter`.  
- Additionally, it sets up CORS configurations, specifying which origins, HTTP methods, and headers are allowed to interact with the API.
