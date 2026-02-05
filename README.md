# Angular Authentication Project

This project is a practice application for learning Angular 19+, Routing, and Reactive Forms. It features a modern UI built with Tailwind CSS and implements a multi-step registration flow.

## Features

-   **User Registration**:
    -   **Multi-step Form**: Split into Personal Details and Account Details.
    -   **State Persistence**: Data is preserved between steps using a `RegisterStateService` (Signals-based).
    -   **Validation**: 
        -   Required fields
        -   Email format
        -   Minimum length (Password)
        -   Age restriction (18+)
        -   Password matching
-   **User Login**:
    -   Simple reactive form with basic validation.
-   **Routing**:
    -   Child routes for registration steps (`/auth/register/personal`, `/auth/register/account`).
    -   Navigation guards (implicit via router links).
-   **UI/UX**:
    -   **Tailwind CSS**: Modern, clean design with floating label effects and focus rings.
    -   **Responsive**: Mobile-friendly layout.
    -   **Feedback**: Visual error states and messages.

## Tech Stack

-   **Framework**: Angular 19+
-   **State Management**: Angular Signals (`RegisterStateService`)
-   **Styling**: Tailwind CSS (v4)
-   **Forms**: Reactive Forms

## Getting Started

### Prerequisites

-   Node.js (LTS version recommended)
-   npm

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/hardeep75way/user-registration-angular.git
    cd user-registration-angular
    ```

2.  Install dependencies:
    ```bash
    npm install
    ```

### Development Server

Run `ng serve` for a dev server. Navigate to `http://localhost:4200/`. The application will automatically reload if you change any of the source files.

## Project Structure

```
src/app/
├── auth/
│   ├── login/          # Login component
│   └── register/       # Register parent component
│       ├── step-personal/ # Step 1: Name, Age
│       ├── step-account/  # Step 2: Email, Password
│       └── validators/    # Custom validators
├── services/
│   └── registe-state.service.ts # Signals store for form state
└── app.routes.ts       # Routing configuration
```

## Refactoring Notes

-   Templates for `Login`, `StepPersonal`, and `StepAccount` have been extracted to separate HTML files for better maintainability.
-   `RegisterStateService` handles data passing between sibling routes in the registration flow.
