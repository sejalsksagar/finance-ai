# 💰 Finance AI

Finance AI is an AI-powered personal finance analytics platform that
helps users track expenses, analyze spending behavior, and receive
intelligent financial insights.

The platform combines full‑stack web development with AI‑powered
analytics to generate actionable financial recommendations.

------------------------------------------------------------------------

## 🚀 System Overview

Finance AI is composed of three main services:

1.  Frontend
2.  Backend API
3.  AI Engine

Finance AI follows a modular architecture separating the UI, backend services, database, and AI engine.

------------------------------------------------------------------------

## 🏗 Architecture Diagram

```
        ┌─────────────────────────────┐
        │        React Frontend       │
        │  Vite + Tailwind + Axios   │
        └──────────────┬──────────────┘
                       │ REST API (JWT)
                       ▼
        ┌─────────────────────────────┐
        │      Spring Boot Backend     │
        │                              │
        │  • Authentication (JWT)      │
        │  • Account Management        │
        │  • Transaction Services      │
        │  • Analytics APIs            │
        │  • AI Engine Integration     │
        └──────────────┬──────────────┘
                       │
          ┌────────────┴────────────┐
          ▼                         ▼
 ┌─────────────────┐      ┌─────────────────────┐
 │   MySQL DB      │      │   Python AI Engine  │
 │                 │      │   FastAPI Service   │
 │ Users           │      │ Spending Analysis   │
 │ Accounts        │      │ Budget Insights     │
 │ Transactions    │      │ Financial Advice    │
 └─────────────────┘      └─────────────────────┘
```

------------------------------------------------------------------------

## 📦 Project Repositories

Frontend
https://github.com/sejalsksagar/finance-ai-frontend

Backend
https://github.com/sejalsksagar/finance-ai-backend

AI Engine
https://github.com/sejalsksagar/finance-ai-engine

------------------------------------------------------------------------

## 🛠 Tech Stack

Frontend - React - Vite - Tailwind CSS - Axios

Backend - Java 17 - Spring Boot - Spring Security - JPA / Hibernate -
MySQL

AI Engine - Python - FastAPI - Data analysis / LLM integration

------------------------------------------------------------------------

## ✨ Features

-   Secure JWT authentication
-   Bank account management
-   Transaction tracking
-   Spending analytics dashboard
-   AI‑generated financial insights
-   Budget recommendations

------------------------------------------------------------------------

## 🎯 Project Goals

Finance AI demonstrates:

-   Full‑stack system architecture
-   Secure API development
-   Financial data modeling
-   AI integration with backend services
-   Scalable backend design

------------------------------------------------------------------------

## 🔮 Future Enhancements

-   Investment portfolio tracking
-   ML spending prediction
-   Financial anomaly detection
-   Mobile application
-   Cloud deployment
-   Real‑time financial insights

------------------------------------------------------------------------

