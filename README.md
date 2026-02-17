# Sleep Disorder Classification Project

This is a Django-based web application that utilizes Machine Learning algorithms to classify sleep disorders based on various health metrics.

## Features

-   **User Registration & Login:** secure user authentication.
-   **Data Analysis:** Visualize dataset matrices and model evaluations.
-   **Prediction System:** Users can input health data (Age, Sleep Duration, Physical Activity, Heart Rate, BP, Daily Steps) to get a prediction for potential sleep disorders.
-   **Admin Panel:** Manage users and view system status.

## Prerequisites

Ensure you have Python installed. The project relies on the following libraries:

-   Django
-   pandas
-   numpy
-   scikit-learn
-   matplotlib

## Installation

1.  **Clone/Download the repository** and navigate to the project directory:

    ```bash
    cd "path/to/Sleep_Disorder/CODE/Sleep_Disorder"
    ```

2.  **Install dependencies:**

    You can install the required packages using pip:

    ```bash
    pip install django pandas numpy scikit-learn matplotlib
    ```

## Usage

1.  **Run the development server:**

    ```bash
    python manage.py runserver
    ```

2.  **Access the application:**

    Open your web browser and go to: `http://127.0.0.1:8000/`

3.  **Admin Credentials:**

    To access the admin panel or activate users:
    -   **Username:** `admin`
    -   **Password:** `admin`

## Project Structure

-   `Sleep_Disorder/`: Main project configuration.
-   `users/`: Handles user interactions, registration, and the ML detailed prediction logic.
-   `admins/`: Manages administrative tasks.
-   `templates/`: HTML templates for the UI.
-   `static/`: CSS, JavaScript, and images.
-   `media/`: Stores datasets and generated plots.
