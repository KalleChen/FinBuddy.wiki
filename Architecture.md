# FinBuddy Project Architecture

## Overview

FinBuddy is a comprehensive Personal Finance Tracker. The backend is built using Django and GraphQL, while the frontend is a Progressive Web App (PWA).

## Components

### Backend (Django hosted on GCP)

#### Models
- **User**: Information about the user accounts.
- **Income**: Stores income data.
- **Expense**: Stores expense data.
- **Budget**: Stores budget data.

#### Views
- **Authentication**: Handles user login and token management.
- **Data Management**: CRUD operations for income, expenses, and budgets.

#### GraphQL API
- **User Queries**: Retrieve user profile.
- **Income Queries and Mutations**: Create, read, update, and delete income data.
- **Expense Queries and Mutations**: Create, read, update, and delete expense data.
- **Budget Queries and Mutations**: Create, read, update, and delete budget data.

### Frontend (PWA hosted on Vercel)

- **Login Page**: User login and registration.
- **Dashboard**: Real-time overview of income, expenses, and budgets.
- **Income Page**: Form to add/edit income.
- **Expense Page**: Form to add/edit expenses.
- **Budget Page**: View and set budgets.

### Database (PostgreSQL)

- Hosted on Google Cloud Platform.
- Stores user profiles, income records, expense records, and budgets.

## Data Flow

1. **User Authentication**: GraphQL mutation for user login and token generation.
2. **Income Data**: GraphQL queries and mutations for CRUD operations on income data.
3. **Expense Data**: GraphQL queries and mutations for CRUD operations on expense data.
4. **Budget Data**: GraphQL queries and mutations for CRUD operations on budget data.

## Deployment

- **Backend**: Hosted on Google Cloud Platform (GCP).
- **Frontend**: Hosted on Vercel.
- **Database**: PostgreSQL instance also hosted on GCP.

---

```mermaid
graph TD
    A[FinBuddy Infrastructure] -->|Backend| B[GCP]
    A -->|Frontend| C[Vercel]
    A -->|Database| D[GCP]
    
    B --> E[Django]
    B --> F[GraphQL API]
    
    C --> G[PWA Frontend]
    
    D --> H[PostgreSQL]
    
    E -->|Connects to| H
    F -->|Connects to| H
    G -->|Fetches data from| F

```
