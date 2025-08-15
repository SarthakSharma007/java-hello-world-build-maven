# java-hello-world-build-maven

Task 8: Run a Simple Java Maven Build Job in Jenkins
This repository contains the submission for Task 8 of the Elevate Labs Internship. The objective was to create a simple CI (Continuous Integration) job in Jenkins to build a Java application using Maven.

📝 Objective
The primary goal was to learn the fundamentals of CI/CD by configuring a Jenkins Freestyle job to automatically compile and package a Java application pulled from a Git repository.

🛠️ Tools Used
Java: The programming language for the application.

Maven: The build automation tool used to manage dependencies and the project lifecycle.

Jenkins: The automation server used to orchestrate the build process.

Git & GitHub: The version control system and repository hosting service.

🚀 Steps Completed
Created Java Application: A simple "Hello World" Java application was created along with a corresponding pom.xml file to define the project structure and build requirements for Maven.

Pushed to GitHub: The application code was pushed to this GitHub repository.

Configured Jenkins:

Installed and configured Maven within Jenkins via the Global Tool Configuration.

Created a new Freestyle project.

Configured Jenkins Job:

Linked the job to this GitHub repository in the Source Code Management section.

Set the correct branch to main.

Added a build step to Invoke top-level Maven targets.

Set the Maven goal to clean package to compile the code and package it into a .jar file.

Ran the Build: The job was triggered manually, and the build process was monitored via the Console Output.

✅ Deliverable: Successful Build Output
Here is the screenshot of the Jenkins console output showing the BUILD SUCCESS message, confirming that the job ran correctly.

(Remember to place your screenshot in the repository and ensure the filename matches)

🧠 Outcome
This task provided hands-on experience with the core concepts of Continuous Integration. I learned how to:

Create and configure a Jenkins job.

Integrate Jenkins with Git and GitHub.

Use Jenkins to automate a Maven build process.

Read and debug Jenkins console output to troubleshoot issues.

This forms a foundational understanding of how CI/CD pipelines are initiated.

![Jenkins Dashboard](Screenshot%202025-08-15%20195331.png)

