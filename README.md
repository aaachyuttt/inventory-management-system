# Inventory Management System

**A multi-location inventory, sales and purchasing platform built for the tile, marble and natural stone industry.**

![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-Language-3178C6?logo=typescript&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-API-FF2D20?logo=laravel&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-Styling-06B6D4?logo=tailwindcss&logoColor=white)
![Project](https://img.shields.io/badge/Project-Portfolio_Showcase-334155)

[Overview](#overview) · [Features](#key-features) · [Screenshots](#application-showcase) · [Technology](#technology-stack) · [Contact](#contact)

<!-- Add your dashboard screenshot at the path below. -->
![Inventory management system dashboard](./Screenshot%202026-12-24%20at%2017.27.18.png)

## Overview

This inventory management system was developed to address the day-to-day operational needs of tile, marble and stone merchants. It brings stock management, product information, sales, quotations and purchasing into a centralised application, helping businesses manage inventory across multiple locations.

The system has been tested with real UK tile and marble business, providing practical insight into industry-specific workflows and operational requirements.

This repository is a portfolio showcase of the application's functionality, interface and technical approach, intended for recruiters, engineering teams and prospective clients.

## The business problem

Managing stock across showrooms and warehouses can become difficult when product availability, customer enquiries, quotations and supplier purchases are handled through disconnected systems or spreadsheets.

This project aims to provide a single operational platform that helps businesses:

- View current product availability across multiple locations.
- Connect internal stock information with a customer-facing product search website.
- Manage product records and customer information centrally.
- Support sales, quotation and purchasing workflows.
- Reduce reliance on disconnected stock records and repeated manual checks.

## Key features

| Module | Functionality |
| --- | --- |
| **Inventory management** | Real-time stock visibility across multiple locations. |
| **Product management** | Product records, categories and related catalogue data. |
| **Sales and quotations** | Support for sales and customer quotation workflows. |
| **Purchasing** | Support for purchasing and incoming inventory workflows. |
| **Customer management** | Customer records and a dedicated customer management interface; further integration is in development. |
| **Customer-facing integration** | Stock information linked to a customer-facing product search website. |
| **Split Dispatch** | split dispatch with delivery note, picking list and packing label. |
| **Conversion** | Square meter to per unit and perunit to square meter convertion while entering price. |
| **Kiosk System for showroom** | Square meter to per unit and perunit to square meter convertion while entering price. |

## Application showcase

The screenshots below demonstrate the main application areas. They are intended to illustrate both the user experience and the underlying business workflows.

<!-- Replace these image paths if your screenshot filenames differ. Remove sections for screens you do not wish to publish. -->

### 01. Dashboard

![Application dashboard](./Screenshot%202026-12-24%20at%2017.27.18.png)

A central entry point for navigating the application's operational modules.

### 02. Stock management

![Multi-location stock management](./Screenshot%202026-12-24%20at%2017.30.56.png)

An interface for viewing product stock and availability across business locations.

### 03. Product catalogue

![Product catalogue and management](./Screenshot%202026-12-24%20at%2017.47.11.png)

A structured product catalogue for managing product information and categories.

### 04. Sales and quotations

![Sales order receipt](./Screenshot%202026-12-24%20at%2017.27.53.png)

![Dispatch](./Screenshot%202026-12-24%20at%2017.29.00.png)

A dedicated workflow for sales, customer receipt and dispatch.

### 05. Purchasing


An interface supporting the purchasing process and inventory replenishment.

### 06. Customer management

![Customer management interface](./Screenshot%202026-12-24%20at%2017.29.28.png)

A dedicated interface for organising customer information.

### 07. Customer-facing product search


A customer-facing website connected to product and stock availability information.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, TypeScript |
| Build tooling | Vite |
| UI and styling | Tailwind CSS, shadcn/ui |
| Navigation | React Router |
| API communication and server state | Axios, TanStack Query |
| Backend | Laravel, REST API |
| Frontend organisation | Feature-based architecture |

## Technical approach

The application follows a frontend–backend separation, with a React and TypeScript interface communicating with a Laravel API. The frontend is organised around business features, allowing related components and workflows to be grouped together.

```mermaid
flowchart LR
    A[Internal inventory application] <--> B[Laravel REST API]
    B <--> C[(Business data)]
    D[Customer-facing product search] <--> E[Product and stock information]
    E <--> B
```

*High-level conceptual view of the application and its stock information integration.*

Engineering areas demonstrated by this project include:

- Building a typed, component-based frontend for a real business domain.
- Organising a growing application around independent business features.
- Working with REST APIs, paginated data and server-state management.
- Designing reusable dashboard interfaces and operational workflows.
- Connecting stock management to customer-facing product availability.
- Translating practical business requirements into software features.

## Project status

The core inventory, sales, quotation and purchasing workflows have been developed and the system has been tested in a real business context. Further development includes planned CRM.

Planned features are not presented as completed functionality.

## Demo
https://demo.tileledger.com

## About this repository

This public repository is intended to showcase the project through documentation and application screenshots. The portfolio focuses on the system's functionality and engineering approach rather than exposing confidential business information.

<!-- Before publishing: use anonymised demo data. Remove this comment if desired. Do not commit credentials, API keys, .env files, customer details, or confidential company information. If you publish source code, add setup instructions and an appropriate licence. -->

## Contact

I am interested in opportunities to build practical software products, business management systems and full-stack web applications. I welcome discussions with recruiters, engineering teams and businesses interested in inventory management or custom software solutions.

<!-- Replace the placeholders below with your own details. -->

- **Developer:** Achut Adhikari 
- **Email:** aaachyuttt@gmail.com /achut.dev@gmail.com

If you would like to discuss the project, arrange a demonstration or explore a potential collaboration, please get in touch.
