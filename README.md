**🎓 Cloud-Based Student Placement and Recruitment Management Portal**

A cloud-based student placement and recruitment management platform designed to simplify campus placement activities, improve coordination between students, placement officers, and recruiters, and demonstrate scalable cloud deployment using AWS and Docker.

**📌 About the Project**

The Cloud-Based Student Placement and Recruitment Management Portal provides a common online platform for students, placement officers, and recruiters to manage and coordinate campus recruitment activities.

The portal allows students to create and update their profiles, upload resumes, explore available job opportunities, and apply for suitable positions.

Placement officers can manage student information, publish placement updates, coordinate recruitment activities, and track application and selection status.

Recruiters can share job requirements, review eligible student profiles, shortlist applicants, and communicate interview and selection details.

The system aims to reduce manual paperwork, avoid scattered communication, and make placement-related information easily accessible. By using cloud infrastructure, the portal provides centralized data access and flexibility to access the system through the internet. Role-based access ensures that students, placement officers, and recruiters can access the functions relevant to their responsibilities.

The project demonstrates how AWS cloud services and Docker can be integrated to build a scalable, accessible, and manageable application infrastructure.

**✨ Features**

Student Features

Student registration and secure login.

Create and update student profiles.

Upload and manage resumes.

View available job opportunities.

Explore company details and job requirements.

Apply for suitable job opportunities.

Track application and selection status.

View placement announcements and updates.

Placement Officer Features

Secure placement officer login.

Manage student information and profiles.

Publish placement announcements and updates.

Manage company and recruiter information.

Coordinate recruitment drives and activities.

Monitor student applications.

Track application and selection status.

Manage placement-related information centrally.

Recruiter Features

Recruiter registration and login.

Share company and job requirements.

View eligible student profiles.

Review student applications and resumes.

Shortlist suitable applicants.

Communicate interview schedules.

Update interview and selection details.

Application Status Management

Applications follow a structured recruitment lifecycle:

Applied → Under Review → Shortlisted → Interview Scheduled → Selected / Rejected

**🛠️ Technologies & Cloud Services**

Technology / Service

Purpose

Docker

Application containerization

Amazon EC2

Application hosting

AWS Application Load Balancer

Traffic distribution

AWS Auto Scaling

Automatic infrastructure scaling

Amazon RDS

Persistent database storage

Amazon S3

Resume and document storage

Amazon VPC

Isolated cloud networking

Public & Private Subnets

Network segmentation

AWS IAM

Access and permission management

Amazon CloudWatch

Monitoring and logging

**☁️ Cloud Architecture**

The application uses AWS cloud infrastructure to support application hosting, secure data storage, traffic management, scalability, and monitoring.

**Architecture Flow:**

      Students / Placement Officers / Recruiters
                         |
                         v
                Web Application
                         |
                         v
             Application Load Balancer
                         |
                         v
                    Amazon EC2
                 (Docker Containers)
                         |
              -----------------------
              |                     |
              v                     v
          Amazon RDS             Amazon S3
       (Application Data)     (Resume & Documents)

              AWS Auto Scaling
              AWS CloudWatch
              AWS IAM
              Amazon VPC
         (Public & Private Subnets)

**AWS Services Used**

Amazon VPC: Provides an isolated networking environment for application resources.

Amazon EC2: Hosts the web application in the AWS cloud.

Docker: Packages the application and its dependencies into containers for consistent deployment.

Application Load Balancer: Distributes incoming application requests across healthy application instances.

AWS Auto Scaling: Adjusts the number of EC2 instances based on application demand.

Amazon RDS: Stores student profiles, recruiter information, job requirements, applications, and selection records.

Amazon S3: Stores uploaded student resumes and placement-related documents.

AWS IAM: Manages access permissions for AWS resources.

Amazon CloudWatch: Monitors infrastructure performance and collects application logs and metrics.

**🔄 Application Workflow**

Students, placement officers, and recruiters access the portal through the internet.

Users log in according to their assigned roles.

Students create profiles and upload their resumes.

Placement officers manage student information and publish placement updates.

Recruiters share job requirements and recruitment opportunities.

Students explore available opportunities and apply for suitable positions.

Recruiters review eligible student profiles and applications.

Recruiters shortlist applicants and communicate interview details.

Placement officers coordinate recruitment activities and monitor application progress.

Students can track their application and selection status through the portal.

**🎯 Project Objectives**

Simplify and organize the institutional campus placement process.

Provide a common online platform for students, placement officers, and recruiters.

Reduce manual paperwork and scattered communication.

Centralize student, recruiter, and placement-related information.

Enable students to access job opportunities and apply online.

Help recruiters review eligible student profiles and manage recruitment activities.

Provide role-based access to different categories of users.

Deploy the application using Docker and Amazon EC2.

Support scalable application hosting using Load Balancing and Auto Scaling.

Maintain persistent application data using Amazon RDS.

Provide centralized resume and document storage using Amazon S3.

Monitor application and infrastructure health using Amazon CloudWatch.

**🚀 Future Enhancements**

Automated email and SMS notifications for placement updates.

Online aptitude tests and assessment integration.

AI-based resume screening and student-job matching.

Advanced placement analytics and reporting dashboards.

Automated interview scheduling.

Video interview integration.

Automated CI/CD pipeline using GitHub Actions.

Infrastructure provisioning using Terraform.

**👨‍💻 Project Team**

Cloud Computing – Project [17]

**Team Details**

2520030189-Alluru Akshaya

2520030211-Y.Bhaarathi

2520030402-R.Pravalika

**Guide Details**

Dr.V.Sireesha

**📌 Conclusion**

The Cloud-Based Student Placement and Recruitment Management Portal provides a centralized digital solution for managing institutional placement activities and improving coordination between students, placement officers, and recruiters.

By integrating Docker with AWS services such as EC2, RDS, S3, Application Load Balancer, Auto Scaling, VPC, IAM, and CloudWatch, the project demonstrates important cloud computing concepts including containerization, cloud deployment, scalable infrastructure, secure access management, persistent data storage, and infrastructure monitoring.

The system aims to make campus recruitment more transparent, efficient, accessible, and well-organized while providing practical exposure to AWS cloud technologies.
