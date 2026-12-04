## 🎲 Six Dice Color Yahtzee: Las Vegas Edition
**A Java Swing implementation of the classic dice game with a colorful twist**.  
An extra die and colored faces bring new scoring categories - like *Huge Straight, Painted House, Rainbow* and *Flush*!  
In addition, there's a new section to earn Color Bonus, similar to the classic Ones-Sixes bonus!

### 📖 Project Overview
Experience Yahtzee like never before! This **Java desktop app** brings a Las Vegas theme to the game.  
Unlike traditional Yahtzee, it combines **six-dice mechanics** with **Color Yahtzee** rules for deeper strategy.  
Built with a clean **MVC-inspired architecture**, it uses **Java Swing** for the UI and **MySQL** for data storage.

### ✨ Key Features
*   **Six Dice Gameplay**: A rare variation with more strategy and higher scoring than the standard 5-dice game.
*   **Color Yahtzee Integration**: Scoring is based on both numbers and dice colors, offering a fresh layer of strategy.
*   **Las Vegas Theme**: Custom-designed dice assets and "Hold" buttons in Vegas style!
*   **Live Leaderboard**: A dynamic **MySQL High Score** system that tracks top performers across sessions.
*   **Secure & Modular**: Safe database credential management using externalized .properties file.

### 🛠️ Tech Stack & Architecture
*   **Language**: Java
*   **GUI Framework**: Java Swing
*   **Database**: MySQL 8.0+
*   **Build System**: Maven
*   **Database Connectivity**: JDBC

### 🚀 How to run it

To run this project locally, you will need to set up your local environment:

1.  **Database Setup**: Ensure you have a MySQL server running and create a database for the project.
    *  The MySQL script for the database is relatively simple:
       ```sql
       CREATE DATABASE Yahtzee;
       USE Yahtzee;
       CREATE TABLE hiscore (playerName VARCHAR(20), score INT, date DATETIME);
       ```
2.  **Configuration**:
    *   Locate the `dbconfig.properties.example` file in the project root.
    *   Create a copy of it and rename the copy to `dbconfig.properties`.
    *   Open `dbconfig.properties` and fill in your local MySQL **root password**.
    *   *(Note: The application currently uses 'root' as the default database user).*
3.  **Build & Run**:
    *   Open the project in NetBeans (or your preferred IDE).
    *   Clean and Build the project using Maven.
    *   Run the `SixDiceColorYahtzee` class to start the game.
  
TODO: Add possibility to play against AI opponents \
TODO: Add sounds
