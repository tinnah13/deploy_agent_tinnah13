This project automates the setup of a Student Attendance Tracker workspace using a shell script. Instead of manually creating directories and files, the script builds the entire project structure, updates configuration settings, validates the environment, and safely handles interruptions.

The goal is to demonstrate Infrastructure as Code (IaC) principles by making the setup process reproducible, efficient, and reliable.

The script performs the following steps:

Prompts the user for a project name.

Creates the required directory structure.

Generates necessary files.

Allows the user to update attendance thresholds.

Uses stream editing to modify configuration values.

Checks if Python is installed.

Confirms the project setup.

