# Spring Security

---

# What is Spring Security?

Spring Security is a powerful authentication and authorization framework for Spring applications. It protects applications from unauthorized access by verifying **who the user is (Authentication)** and **what the user is allowed to do (Authorization)**.

It integrates deeply with the Spring ecosystem and secures applications using a chain of servlet filters before the request reaches the controller.

---

# Why do we need Spring Security?

Without Spring Security:

- Anyone can access APIs
- Passwords may be stored insecurely
- No role-based access
- No protection against attacks like CSRF, Session Fixation, Clickjacking

With Spring Security:

- Authentication
- Authorization
- Password Encryption
- JWT/OAuth2 Support
- Session Management
- CSRF Protection
- CORS Integration
- Method Level Security
- Security Headers

---

# Core Concepts

## Authentication

Verifies the identity of the user.

Example:

```
Username : admin
Password : password
```

If credentials are correct:

```
Authenticated = true
```

---

## Authorization

Determines what an authenticated user is allowed to access.

Example:

```
ADMIN
 ├── Create Book
 ├── Delete Book
 └── Manage Users

USER
 ├── View Books
 └── Borrow Books
```

---

## Principal

Represents the currently logged-in user.

Example:

```
admin@gmail.com
```

---

## Credentials

Proof of identity.

Example:

```
Password
JWT Token
OAuth Access Token
```

---

## GrantedAuthority

Represents permissions.

Example:

```
ROLE_ADMIN
ROLE_USER

READ_BOOK
DELETE_BOOK
```

---

## Security Context

Stores the current Authentication object for the current request.

```
SecurityContextHolder
        │
        ▼
SecurityContext
        │
        ▼
Authentication
```

---

# How Spring Security Works

Spring Security works using a **Filter Chain**.

Every HTTP request passes through multiple security filters before reaching the controller.

If authentication fails, the request never reaches the controller.

---

# Important Classes / Components

---

## DelegatingFilterProxy

- Registered with Tomcat
- Entry point to Spring Security
- Delegates request to Spring-managed filters

---

## FilterChainProxy

- Central manager of all Security Filter Chains
- Chooses the correct SecurityFilterChain
- Executes filters one by one

---

## SecurityFilterChain

Contains ordered security filters.

Example:

```
SecurityContextHolderFilter

CsrfFilter

LogoutFilter

UsernamePasswordAuthenticationFilter

JwtAuthenticationFilter

AnonymousAuthenticationFilter

AuthorizationFilter
```

---

## SecurityContextHolder

Stores Authentication object for current thread.

```
SecurityContextHolder
        │
        ▼
SecurityContext
        │
        ▼
Authentication
```

---

## Authentication

Represents authenticated user.

Contains:

- Principal
- Credentials
- Authorities
- Authenticated Flag

---

## UsernamePasswordAuthenticationToken

Implementation of Authentication.

Two states:

Before login

```
authenticated = false
```

After login

```
authenticated = true
```

---

## AuthenticationManager

Responsible for authenticating users.

Usually implemented by

```
ProviderManager
```

---

## ProviderManager

Delegates authentication to AuthenticationProvider.

```
AuthenticationManager
        │
        ▼
ProviderManager
        │
        ▼
AuthenticationProvider
```

---

## AuthenticationProvider

Knows how to verify credentials.

Common implementation:

```
DaoAuthenticationProvider
```

---

## DaoAuthenticationProvider

Authenticates using:

- UserDetailsService
- PasswordEncoder

---

## UserDetailsService

Loads user from database.

```
loadUserByUsername()
```

---

## UserDetails

Represents authenticated user.

Contains

- username
- password
- authorities
- account status

---

## PasswordEncoder

Verifies encrypted password.

Common implementation:

```
BCryptPasswordEncoder
```

---

## AuthorizationFilter

Checks whether authenticated user can access endpoint.

Example

```
hasRole("ADMIN")
```

---

## JwtAuthenticationFilter

Custom filter.

Responsibilities:

- Read Authorization header
- Extract JWT
- Validate JWT
- Load UserDetails
- Set Authentication in SecurityContext

---

## JwtService

Responsible for

- Generate JWT
- Validate JWT
- Extract Username
- Extract Claims

---

# Complete Request Flow (General)

```text
Browser
        │
        ▼
Tomcat
        │
        ▼
DelegatingFilterProxy.doFilter()
        │
        ▼
FilterChainProxy.doFilter()
        │
        ▼
Find matching SecurityFilterChain
        │
        ▼
SecurityContextHolderFilter.doFilter()
        │
        ▼
CsrfFilter.doFilter()
        │
        ▼
LogoutFilter.doFilter()
        │
        ▼
JwtAuthenticationFilter.doFilterInternal()
        │
        │
        ├── Extract Authorization Header
        │
        ├── Validate JWT (if present)
        │
        ├── Load UserDetails
        │
        └── Set Authentication into SecurityContextHolder
        │
        ▼
AnonymousAuthenticationFilter.doFilter()
        │
        ▼
AuthorizationFilter.doFilter()
        │
        │
        ├── Permit Request
        │
        └── Reject (403)
        │
        ▼
DispatcherServlet.doDispatch()
        │
        ▼
Controller
        │
        ▼
Service
        │
        ▼
Repository
        │
        ▼
Database
```

---

# Login Flow (Username + Password → JWT)

```text
Browser
        │
        ▼
Tomcat
        │
        ▼
DelegatingFilterProxy.doFilter()
        │
        ▼
FilterChainProxy.doFilter()
        │
        ▼
Find matching SecurityFilterChain
        │
        ▼
SecurityContextHolderFilter.doFilter()
        │
        ▼
CsrfFilter.doFilter()
        │
        ▼
LogoutFilter.doFilter()
        │
        ▼
JwtAuthenticationFilter.doFilterInternal()
        │
        │
        ├── request.getHeader("Authorization")
        │
        ├── Header missing
        │
        └── filterChain.doFilter()
                    │
                    ▼
AnonymousAuthenticationFilter.doFilter()
                    │
                    ▼
AuthorizationFilter.doFilter()
                    │
                    ▼
DispatcherServlet.doDispatch()
                    │
                    ▼
AuthController.login()
                    │
                    ▼
authenticationManager.authenticate(...)
                    │
                    ▼
ProviderManager.authenticate()
                    │
                    ▼
DaoAuthenticationProvider.authenticate()
                    │
                    ▼
retrieveUser(...)
                    │
                    ▼
CustomUserDetailsService.loadUserByUsername()
                    │
                    ▼
UserRepository.findByEmail()
                    │
                    ▼
Database
                    │
                    ▼
Return UserDetails
                    │
                    ▼
PasswordEncoder.matches()
                    │
                    ▼
Create authenticated
UsernamePasswordAuthenticationToken
                    │
                    ▼
Return Authentication
                    │
                    ▼
JwtService.generateToken(authentication)
                    │
                    ▼
Jwts.builder()
                    │
                    ▼
Generate JWT
                    │
                    ▼
Return LoginResponse(token)
                    │
                    ▼
Browser stores JWT
```

---

# Authenticated Request Flow (JWT Validation)

```text
Browser
        │
        │ Authorization: Bearer eyJhbGciOi...
        ▼
Tomcat
        │
        ▼
DelegatingFilterProxy.doFilter()
        │
        ▼
FilterChainProxy.doFilter()
        │
        ▼
SecurityContextHolderFilter.doFilter()
        │
        ▼
JwtAuthenticationFilter.doFilterInternal()
        │
        ▼
Read Authorization Header
        │
        ▼
Extract JWT
        │
        ▼
JwtService.extractUsername()
        │
        ▼
CustomUserDetailsService.loadUserByUsername()
        │
        ▼
UserRepository.findByEmail()
        │
        ▼
Database
        │
        ▼
JwtService.isTokenValid()
        │
        ▼
Create authenticated
UsernamePasswordAuthenticationToken
        │
        ▼
SecurityContextHolder.setAuthentication()
        │
        ▼
Continue Filter Chain
        │
        ▼
AuthorizationFilter
        │
        ├── Has Required Role
        │          │
        │          ▼
        │    DispatcherServlet
        │          │
        │          ▼
        │      Controller
        │
        └── No Role
                   │
                   ▼
             HTTP 403 Forbidden
```

---

# Important Code Snippets

## SecurityFilterChain

```java
@Bean
SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {

    http
        .csrf(AbstractHttpConfigurer::disable)
        .sessionManagement(session ->
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .authorizeHttpRequests(auth -> auth
                .requestMatchers("/auth/login").permitAll()
                .requestMatchers(HttpMethod.GET, "/books/**").permitAll()
                .requestMatchers("/borrow/**").hasAnyRole("USER", "ADMIN")
                .requestMatchers(HttpMethod.POST, "/books/**").hasRole("ADMIN")
                .anyRequest().authenticated()
        )
        .addFilterBefore(jwtAuthenticationFilter,
                UsernamePasswordAuthenticationFilter.class);

    return http.build();
}
```

---

## AuthenticationManager

```java
Authentication authentication =
        authenticationManager.authenticate(
            new UsernamePasswordAuthenticationToken(
                request.email(),
                request.password()
            )
        );
```

---

## UserDetailsService

```java
@Override
public UserDetails loadUserByUsername(String email) {

    return userRepository.findByEmail(email)
            .orElseThrow(() ->
                    new UsernameNotFoundException(email));
}
```

---

## JWT Generation

```java
String token = jwtService.generateToken(authentication);
```

---

## Setting Authentication

```java
SecurityContextHolder.getContext()
        .setAuthentication(authentication);
```

---

# Real Project Usage

### Library Management System

### Public APIs

```
POST /auth/login

POST /users

GET /books
```

---

### Protected APIs

```
POST /borrow

PUT /borrow/return

GET /profile
```

---

### ADMIN Only

```
POST /books

PUT /books

DELETE /books

DELETE /users
```

---

### JWT Flow

```
User Login
      │
      ▼
Receive JWT
      │
      ▼
Store JWT (Browser)
      │
      ▼
Send JWT in Authorization Header
      │
      ▼
Spring Security validates token
      │
      ▼
Request reaches Controller
```

---

# Common Mistakes

### Forgetting to disable CSRF for REST APIs

```
http.csrf(AbstractHttpConfigurer::disable);
```

---

### Wrong filter order

Incorrect:

```
After AuthorizationFilter
```

Correct:

```java
.addFilterBefore(jwtAuthenticationFilter,
        UsernamePasswordAuthenticationFilter.class);
```

---

### Not setting Authentication

Wrong:

```java
Validate JWT only
```

Correct:

```java
SecurityContextHolder.getContext()
        .setAuthentication(authentication);
```

---

### Password comparison using equals()

Wrong

```java
password.equals(dbPassword)
```

Correct

```java
passwordEncoder.matches(rawPassword, encodedPassword)
```

---

### Forgetting Stateless Session

```java
.sessionManagement(session ->
    session.sessionCreationPolicy(
        SessionCreationPolicy.STATELESS))
```

---

### Returning User Entity directly

Wrong

```java
return user;
```

Correct

```java
return UserResponseDto;
```

---

### Missing ROLE_ prefix understanding

```
hasRole("ADMIN")
```

Internally checks:

```
ROLE_ADMIN
```

---

### Not permitting login endpoint

Wrong

```
/auth/login requires authentication
```

Correct

```
permitAll()
```

---

### Forgetting Authorization Header

Correct format:

```
Authorization: Bearer eyJhbGciOi...
```

---

# 30-Second Revision Cheat Sheet

```
Spring Security

Purpose
-------
Authentication + Authorization

Authentication
--------------
Who are you?

Authorization
-------------
What can you access?

Entry Point
-----------
DelegatingFilterProxy

Filter Manager
--------------
FilterChainProxy

Authentication
--------------
AuthenticationManager

Default Manager
---------------
ProviderManager

Authentication Provider
-----------------------
DaoAuthenticationProvider

Load User
---------
UserDetailsService

Verify Password
---------------
PasswordEncoder

Store Logged-in User
--------------------
SecurityContextHolder

JWT Filter
----------
JwtAuthenticationFilter

Generate Token
--------------
JwtService

Final Decision
--------------
AuthorizationFilter

Common Flow
-----------
Browser
→ Filters
→ Authentication
→ Authorization
→ DispatcherServlet
→ Controller
→ Service
→ Repository
→ Database

Login Flow
----------
Username + Password
→ AuthenticationManager
→ ProviderManager
→ DaoAuthenticationProvider
→ UserDetailsService
→ PasswordEncoder
→ Authentication
→ JWT Generated
→ Browser Stores JWT

Authenticated Request
---------------------
JWT
→ JwtAuthenticationFilter
→ Validate Token
→ SecurityContextHolder
→ AuthorizationFilter
→ Controller

Interview Keywords
------------------
Authentication
Authorization
SecurityContextHolder
FilterChainProxy
SecurityFilterChain
AuthenticationManager
ProviderManager
DaoAuthenticationProvider
UserDetailsService
PasswordEncoder
JWT
Stateless
Roles
Authorities
```
