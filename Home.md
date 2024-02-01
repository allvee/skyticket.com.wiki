## Table of Contents

1. [Introduction](#introduction)
    - [1.1 Purpose](#purpose)
    - [1.2 Scope](#scope)
    - [1.3 Glossary](#glossary)
    - [1.4 Overview](#overview)

2. [Overall Description](#overall-description)
    - [2.1 Problem Statement](#problem-statement)
    - [2.2 Existing System](#existing-system)
    - [2.3 Proposed System](#proposed-system)
    - [2.4 Product Functions](#product-functions)
    - [2.5 User’s Characteristics](#users-characteristics)
    - [2.6 Constraints](#constraints)
    - [2.7 Assumptions and Dependencies](#assumptions-and-dependencies)

3. [Requirement Specification](#requirement-specification)
    - [3.1 Functional Requirements](#functional-requirements)
        - [3.1.1 Performance Requirement](#performance-requirement)
        - [3.1.2 Design Constraints](#design-constraints)
        - [3.1.3 Software Requirement](#software-requirement)
        - [3.1.4 Other Requirement](#other-requirement)
    - [3.2 Non-Functional Requirements](#non-functional-requirements)

4. [Diagrams](#diagrams)
    - [4.1 Use Case Diagram](#use-case-diagram)
    - [4.2 Class Diagram](#class-diagram)
    - [4.3 State Diagram](#state-diagram)
    - [4.4 Data Flow Diagrams](#data-flow-diagrams)
        - [4.4.1 Level 0](#level-0)
        - [4.4.2 Level 1](#level-1)
        - [4.4.3 Level 2](#level-2)


## Introduction

### Purpose
The Air Ticket Booking, Travel Guide, and Study Abroad Guide applications represent a comprehensive suite designed to cater to diverse user requirements in the domains of travel and education. This document outlines the functional and non-functional requirements governing the development of these applications.

### Scope

The software suite encompasses the following components:

### Air Ticket Booking System:

The Air Ticket Booking System facilitates the following functionalities:

- User Registration: Allows users to create accounts securely, providing personal information and preferences.
- Flight Search: Enables users to search for flights based on various criteria such as date, time, destination, and airline preferences.
- Booking: Facilitates the booking process by allowing users to select flights, choose seats, and confirm reservations.
- Payment Processing: Integrates payment gateways to securely process transactions for ticket purchases.
- Notification Management: Sends notifications to users regarding booking confirmations, flight updates, and payment receipts.

### Travel Guide:

The Travel Guide component empowers users with the following features:

- Destination Exploration: Provides information about various travel destinations, including attractions, accommodations, and local transportation options.
- Itinerary Planning: Assists users in creating personalized travel itineraries based on their preferences, interests, and budget.
- Social Interaction: Facilitates social interaction among users, allowing them to share travel experiences, tips, and recommendations with each other.

### Study Abroad:

The Study Abroad offers the following functionalities:

- Program Search: Enables prospective students to search for study abroad programs based on criteria such as location, field of study, duration, and cost.
- Application Assistance: Provides guidance and resources to help students navigate the application process for study abroad programs, including visa application support.
- Community Interaction: Allows students to connect with each other, share insights, and seek advice from alumni or current participants of study abroad programs.


### Glossary
- UML: Unified Modeling Language

### Overview
This document provides a general description including characteristics of the users, hardware requirements, and functional and non-functional requirements of the product.

## Overall Description

### Problem Statement
In response to industry demands and user needs, our objective is to develop a sophisticated software suite addressing challenges in airline operations, travel planning, and study abroad processes. This suite aims to streamline operations, enhance user experiences, and improve efficiency across the travel and education sectors

## Existing System

#### Air Ticket Booking System
The current Air Ticket Booking System relies on legacy software that lacks modern features such as real-time updates and automated notifications, leading to inefficiencies and delays in booking processes.

#### Travel Guide
The existing Travel Guide lacks interactive features and personalized recommendations, limiting travelers' ability to plan and customize their trips effectively.

#### Study Abroad Guide
The current Study Abroad Guide lacks comprehensive support for prospective students, including personalized assistance and streamlined application processes.

## Proposed System

#### Air Ticket Booking System
The proposed system will enhance user experience with real-time updates and automated notifications for streamlined booking processes.

#### Travel Guide
The proposed Travel Guide will empower users with personalized recommendations and interactive features for enhanced trip planning.

#### Study Abroad
The proposed Study Abroad will simplify the application process and offer personalized support for students pursuing international education opportunities.

## Product Functions

1. **Air Ticket Booking System:**
   - Search for available flights based on preferred dates, destinations, and other criteria.
   - Select desired flights from search results, comparing options.
   - Review and confirm bookings, ensuring accuracy.
   - Enter traveler information, including passenger names and contact details.
   - Process payments securely through various methods.
   - Cancel reservations as needed, following the airline's policy.

2. **Travel Guide:**
   - Empowers users with destination exploration, itinerary planning, and social interaction.
   - Provides personalized recommendations and interactive maps for attractions and accommodations.
   - Enables user reviews and ratings for shared experiences and travel tips.

3. **Study Abroad:**
   - Assists in researching study abroad programs, application processes, and scholarship opportunities.
   - Offers step-by-step guidance on program selection, application submission, and visa requirements.
   - Provides community forums for students to connect with peers, alumni, and academic advisors.

## User’s Characteristics

**Air Ticket Booking System:**
   - Users include travelers, airline staff, and booking agents.
   - Requires basic computer literacy and internet access.
   - Varied technical expertise, ranging from novice to experienced users.

**Travel Guide:**
   - Targeted at travelers of all ages and backgrounds.
   - Requires basic familiarity with mobile or web-based applications.
   - Users may have diverse travel experiences and preferences.

**Study Abroad:**
   - Students, parents, and academic advisors seeking comprehensive assistance with international education opportunities.
   - Users with access to internet resources, accommodating various language preferences and ensuring inclusivity.
   - Individuals with diverse educational backgrounds and cultural experiences, reflecting the global nature of study abroad endeavors.

## Constraints

**Technical Constraints:**
   - System compatibility with a wide range of devices and web browsers.
   - Dependence on stable internet connectivity for real-time updates.

**Regulatory Constraints:**
   - Compliance with data protection regulations for handling personal information.
   - Adherence to industry standards and regulations for study abroad programs.


## Assumptions and Dependencies

### Assumptions

- Users have access to reliable internet connectivity for accessing the system.
- The system is hosted on secure servers to ensure data protection and privacy.
- Users provide accurate information during registration and usage of the platform.

### Dependencies

- Integration with third-party APIs for accessing flight data, payment processing, and other external services.
- Availability of customer support for addressing technical issues and user inquiries.
- Compliance with industry standards and regulations for data protection, security, and privacy.

## Requirement Specification

### Functional Requirements

#### Performance Requirements

- **User Satisfaction:** Ensure the system meets user expectations for booking, travel, and study functions.
- **Response Time:** Ensure timely responses for all operations within the booking, travel, and study modules.
- **Error Handling:** Implement effective error handling mechanisms to address issues within each module.
- **Safety and Robustness:** Ensure the system is resilient to errors and maintains data integrity across booking, travel, and study functionalities.
- **Portability:** Design modules to be adaptable to various platforms and environments.
- **User Friendliness:** Ensure ease of use and navigation within each module for all types of users.

#### Design Constraints

- **Standard Compliances:** Adhere to industry standards and regulations within the booking, travel, and study domains.
- **Reliability and Fault Tolerance:** Build redundancy and failover mechanisms to ensure uninterrupted service delivery.
- **Security:** Implement robust security measures to protect sensitive data and prevent unauthorized access.

### Non-Functional Requirements

#### Security

- Ensure secure access and data transmission within each module.
- Implement user authentication and authorization mechanisms to control access to booking, travel, and study features.
- Enforce data encryption and secure storage practices to safeguard user information.

#### Reliability

- Maintain high availability of the system components within the booking, travel, and study modules.
- Regularly back up data and ensure quick recovery in case of system failures.
- Conduct thorough testing and monitoring to identify and address potential reliability issues proactively.

#### Availability

- Ensure the booking, travel, and study functionalities are accessible to users 24/7.
- Minimize downtime by deploying redundant servers and load balancing mechanisms.
- Provide contingency plans for handling unexpected disruptions to service availability.

#### Maintainability

- Design modular and well-documented code within each module to facilitate ease of maintenance.
- Establish version control and change management processes to track modifications and updates.

#### Supportability

- Provide comprehensive user documentation and training materials for booking, travel, and study functionalities.
- Offer responsive customer support channels to address user inquiries and issues promptly.

## Diagrams

### Use Case Diagram
![Use Case Diagram](https://github.com/allvee/skyticket.com/blob/main/use_case_diagram.png)

### Class Diagram
![Class Diagram](https://github.com/allvee/skyticket.com/blob/main/class_diagram.png)

### State Diagram
![State Diagram](https://github.com/allvee/skyticket.com/blob/main/state_diagram.png)

### Data Flow Diagrams
   - **Level 0:**  
![Level 0](https://github.com/allvee/skyticket.com/blob/main/level-0.png)

   - **Level 1:**  
![Level 1](https://github.com/allvee/skyticket.com/blob/main/level-1.png)

   - **Level 2:**  
![Level 2](https://github.com/allvee/skyticket.com/blob/main/level-2.png)

