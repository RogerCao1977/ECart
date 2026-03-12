# Shopizer Codebase Overview

**Shopizer** is a Java-based open source e-commerce platform built with Spring Boot, designed as a headless commerce solution with REST APIs.

## 🏗️ Architecture & Technology Stack

### Core Framework
- **Spring Boot 2.5.12** - Main application framework
- **Java 11** - Primary programming language (compatible with Java 17)
- **Maven** - Build and dependency management

### Key Technologies
- **Spring MVC** - Web framework for REST APIs
- **Hibernate/JPA** - ORM for database operations
- **H2 Database** - Default embedded database (with support for MySQL, PostgreSQL, Oracle)
- **Swagger 2.9.2** - API documentation
- **Elasticsearch 7.5.2** - Search functionality
- **Drools 7.32.0** - Business rules engine
- **Infinispan** - Caching layer
- **Docker** - Containerization support

## 📦 Module Structure

The application follows a modular Maven architecture:

### 1. sm-core-model
Domain models and entities
- Product, Category, Customer, Order models
- Catalog, pricing, inventory structures
- Common business entities

### 2. sm-core-modules
Business logic modules
- Service implementations
- Business rules and workflows

### 3. sm-core
Core business services
- Main service layer
- Integration components

### 4. sm-shop-model
Shop-specific models
- Frontend/shop domain objects

### 5. sm-shop
Main web application
- REST API controllers
- Spring Boot application entry point
- Configuration and security

## 🔌 Key Features & Capabilities

### E-commerce Functionality
- Product catalog management
- Shopping cart operations
- Checkout and order processing
- Customer management
- Merchant/store administration
- Inventory management
- Product reviews and ratings
- Digital product delivery

### API & Integration
- RESTful APIs for headless commerce
- Swagger/OpenAPI documentation
- Payment gateway integrations (PayPal, Stripe, Braintree)
- Email services (SMTP, AWS SES)
- File storage (AWS S3, Google Cloud Storage)
- Geolocation services

### Security & Authentication
- JWT-based authentication
- Role-based access control
- Secure payment processing
- Admin and customer user management

## 🚀 Deployment & Operations

### Run Options
1. **Docker containers** - Pre-built images available
2. **Spring Boot executable** - `mvnw spring-boot:run`
3. **Traditional deployment** - WAR file deployment

### Default Configuration
- Port: 8080
- API docs: http://localhost:8080/swagger-ui.html
- Embedded H2 database with file persistence
- Configurable for external databases

## 🏪 Headless Commerce Approach

Shopizer provides:
- **Backend API** - Java/Spring Boot REST services
- **Admin Panel** - Separate administration interface
- **Frontend Demo** - React.js sample storefront
- **API-first design** - Enables custom frontend development

The platform is designed for flexibility, allowing developers to build custom storefronts while leveraging the robust backend e-commerce functionality.