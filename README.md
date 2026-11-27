# 🎓 Cloud-Based Student Placement and Recruitment Management Portal

A cloud-based student placement and recruitment management platform designed to simplify campus recruitment activities, streamline placement operations, and demonstrate scalable cloud deployment using AWS and Docker.

## 📌 About the Project

The Cloud-Based Student Placement and Recruitment Management Portal provides a centralized digital platform for students to create profiles, upload resumes, explore job opportunities, apply for recruitment drives, and track their application status.

It also provides placement administrators with tools to manage student records, company details, job openings, recruitment drives, and placement activities.

The project demonstrates the integration of cloud computing technologies to build a scalable, secure, manageable, and reliable application infrastructure.

## ✨ Features

### Student Features

- Student registration and login.
- Create and update student profiles.
- Upload and manage resumes.
- View available job opportunities.
- Explore company and recruitment drive details.
- Apply for eligible job opportunities.
- Track application and selection status.

### Placement Administrator Features

- Secure administrator login.
- Manage student profiles and records.
- Add, edit, and delete company details.
- Create and manage recruitment drives.
- Post job opportunities and eligibility criteria.
- View student applications.
- Update application and selection status.
- Monitor placement activities and recruitment progress.

### Recruitment Management

Applications follow a structured lifecycle:

`Applied → Under Review → Shortlisted → Interview Scheduled → Selected / Rejected`

## 🛠️ Technologies & Cloud Services

| **Technology / Service** | **Purpose** |
|---|---|
| Docker | Application containerization |
| Amazon EC2 | Application hosting |
| AWS Application Load Balancer | Traffic distribution |
| AWS Auto Scaling | Automatic infrastructure scaling |
| Amazon RDS | Persistent database storage |
| Amazon S3 | Resume and document storage |
| Amazon VPC | Isolated cloud networking |
| Public & Private Subnets | Network segmentation |
| AWS IAM | Access and permission management |
| Amazon CloudWatch | Monitoring and logging |

## ☁️ Cloud Architecture

The application uses AWS cloud infrastructure to support deployment, traffic management, scalability, secure storage, and monitoring.

**Architecture Flow:**

```text
          Student / Admin
                 |
                 v
       Application Load Balancer
                 |
                 v
            Amazon EC2
         (Docker Containers)
                 |
          -----------------
          |               |
          v               v
      Amazon RDS      Amazon S3
      (Database)    (Resume Storage)

        AWS Auto Scaling
        AWS CloudWatch
        AWS IAM
        Amazon VPC
     (Public & Private Subnets)
```

### AWS Services Used

- **Amazon VPC:** Provides an isolated networking environment for the application and its AWS resources.
- **Amazon EC2:** Hosts the application in the AWS cloud.
- **Docker:** Packages the application and its dependencies into containers for consistent deployment.
- **Application Load Balancer:** Distributes incoming application requests across healthy application instances.
- **Auto Scaling:** Adjusts the number of EC2 instances according to application demand.
- **Amazon RDS:** Stores student profiles, company information, job postings, recruitment drives, and application records.
- **Amazon S3:** Stores student resumes and other uploaded documents.
- **AWS IAM:** Controls access to AWS resources using permissions and roles.
- **Amazon CloudWatch:** Collects application logs, infrastructure metrics, and monitoring information.

## 🔄 Application Workflow

1. Student registers and signs in to the portal.
2. Student creates a profile and enters academic and personal details.
3. Student uploads a resume to the platform.
4. Placement administrator adds company details and recruitment opportunities.
5. Students browse available job openings and eligibility criteria.
6. Eligible students apply for recruitment drives.
7. Placement administrators review student applications.
8. Administrators update application and selection statuses.
9. Students track their recruitment progress through the portal.

## 🎯 Project Objectives

- Digitize and simplify the campus placement process.
- Provide a centralized platform for students and placement administrators.
- Maintain student profiles, academic records, and recruitment information.
- Enable secure resume and document storage.
- Deploy the application using Docker and Amazon EC2.
- Distribute incoming requests using an Application Load Balancer.
- Support changing application traffic through Auto Scaling.
- Store application data using Amazon RDS.
- Monitor application and infrastructure health using CloudWatch.
- Demonstrate practical implementation of AWS cloud computing concepts.

## 🚀 Future Enhancements

- Email and SMS notifications for recruitment updates.
- Online aptitude test and assessment integration.
- Automated resume screening.
- AI-based job recommendations for students.
- Company and recruiter login portals.
- Placement analytics and reporting dashboards.
- Automated CI/CD pipeline using GitHub Actions.
- Infrastructure provisioning using Terraform.

## 👨‍💻 Project Team

**Cloud Computing – Project [Your Project Number]**

| **Student ID** | **Name** |
|---|---|
| [Student ID] | [Student Name] |
| [Student ID] | [Student Name] |
| [Student ID] | [Student Name] |

## 📌 Conclusion

This project demonstrates how cloud computing technologies can be integrated into a practical student placement and recruitment management application.

By combining Docker and AWS services such as EC2, RDS, S3, Application Load Balancer, Auto Scaling, VPC, IAM, and CloudWatch, the system illustrates important concepts of containerization, cloud deployment, scalable infrastructure, secure document storage, persistent database management, and infrastructure monitoring.

The project provides practical exposure to AWS cloud services and demonstrates how cloud-based solutions can simplify and modernize institutional placement activities.
