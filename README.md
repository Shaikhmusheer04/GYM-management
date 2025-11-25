# GYM-management
🏋️‍♂️ Fitness Tracking App 2.0 — SQL Project

A complete SQL-based Fitness Tracking System designed to organize and analyze Users, Trainers, Workouts, and Exercises.
This project demonstrates real-world database design, JOINS, VIEWS, subqueries, analytics, and advanced SQL techniques used in fitness applications.

📘 Abstract

The Fitness Tracking App helps users monitor workouts, assigned exercises, and training progress.
By structuring data for Users, Trainers, Workouts, and Exercises, this system:

Ensures easy logging of fitness routines

Motivates consistency

Provides performance insights

Enables trainer–user connectivity

Supports future AI/ML fitness recommendations

🏗️ ER Diagram

The system contains 4 main tables:

Users

Trainers

Workouts

Exercises

Relationships:

One Trainer → Many Users

One User → Many Workouts

One Workout → Many Exercises

🗂️ Database Structure
🔹 Trainers Table

Stores trainer-specific information.

Column	Description
trainer_id	Primary key
user_account_id	Trainer account reference
specialization	Trainer expertise
experience_years	Training experience
cert_no	Certification number
🔹 Users Table
Column	Description
user_id	Primary key
trainer_id	Assigned trainer
name	User name
email	Email address
age	User age
🔹 Workouts Table
Column	Description
workout_id	Primary key
user_id	User who performed workout
workout_date	Date of workout
workout_type	Exercise type
duration_min	Duration in minutes
🔹 Exercises Table
Column	Description
exercise_id	Primary key
workout_id	Workout session reference
exercise_name	Name of exercise
sets	Number of sets
reps	Number of reps per set
🧪 Sample SQL Queries
🔍 SUBQUERIES
✔ Users with workouts longer than average:
SELECT name  
FROM Users  
WHERE user_id IN (
    SELECT user_id 
    FROM Workouts 
    WHERE duration_min > (SELECT AVG(duration_min) FROM Workouts)
);

✔ Trainers with > 5 years of experience:
SELECT name 
FROM Users 
WHERE trainer_id IN (
    SELECT trainer_id 
    FROM Trainers 
    WHERE experience_years > 5
);

✔ Users with reps above average:
SELECT u.name  
FROM Users u
WHERE u.user_id IN (
    SELECT w.user_id
    FROM Workouts w 
    WHERE w.workout_id IN (
        SELECT e.workout_id 
        FROM Exercises e 
        WHERE e.reps > (SELECT AVG(reps) FROM Exercises)
    )
);

🔗 JOINS
✔ Users with trainer specialization:
SELECT U.name AS user_name, T.specialization  
FROM Users U
JOIN Trainers T ON U.trainer_id = T.trainer_id;

✔ Workouts with user name:
SELECT W.workout_id, U.name, W.workout_type, W.duration_min  
FROM Workouts W
JOIN Users U ON W.user_id = U.user_id;

✔ Exercises with workout date + user name:
SELECT E.exercise_id, E.exercise_name, E.sets, E.reps, 
       W.workout_date, U.name AS user_name
FROM Exercises E
JOIN Workouts W ON E.workout_id = W.workout_id
JOIN Users U ON W.user_id = U.user_id;

👁️ VIEWS
✔ View: User Workout Summary
CREATE VIEW User_Workouts AS
SELECT U.name AS userName,
       W.workout_type,
       W.duration_min
FROM Users U
JOIN Workouts W ON U.user_id = W.user_id;

✔ View: Trainer With Assigned Users
CREATE VIEW Trainer_Users AS
SELECT UT.name AS trainerName,
       T.specialization,
       U.name AS userName
FROM Trainers T
JOIN Users UT ON T.user_account_id = UT.user_id
JOIN Users U ON T.trainer_id = U.trainer_id;

🚀 Advanced Features

Parameterized SQL Queries

Window Functions (OVER, PARTITION BY)

Dynamic Views for progress summaries

Index Optimization on key columns

Fully normalized database (3NF)

Constraint-based data validation

JOIN + Aggregate based analytics

📊 Advanced Analytical Queries
✔ Weekly Workout Volume
SELECT u.name,
       SUM(w.duration_min) AS weekly_minutes,
       WEEK(w.workout_date) AS week_number
FROM Workouts w
JOIN Users u ON u.user_id = w.user_id
GROUP BY u.name, WEEK(w.workout_date);

✔ Most Performed Exercises
SELECT exercise_name, COUNT(*) AS times_performed
FROM Exercises
GROUP BY exercise_name
ORDER BY times_performed DESC;

🧠 Machine Learning Extensions (Future Scope)

Workout recommendation using K-Means Clustering

Exercise predictions using Regression models

Dropout prediction using Classification models

Trainer efficiency analysis using ML scoring

Association Rule Mining for “Users who did X also did Y”

🔧 Tech Stack

Database: MySQL / PostgreSQL

Tools: MySQL Workbench, DBeaver

Concepts Used: Joins, Views, Subqueries, CTEs, Normalization, Indexing

Version Control: Git + GitHub

🏁 How to Run

Clone the repository

Import SQL schema

Insert dataset

Run analytical queries

Explore views and subqueries

🙌 Thank You

Feel free to ⭐ star the repo or contribute improvements!
