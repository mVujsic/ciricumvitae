# Mateja Vujsić
Senior Python Backend Engineer

[2026 CV with photo](./Mateja_Vujsic_CV.pdf) | [2026 ATS CV without photo](./Mateja_Vujsic_CV_ATS.pdf) | [LaTeX source](./mateja_vujsic_CV.tex) | [GitHub](https://github.com/mVujsic) | [LinkedIn](https://linkedin.com/in/mateja-vujsic-272ba82a5) | [Email](mailto:mateja.vujsic@gmail.com)

## Quick Navigation

- [Summary](#summary)
- [Experience](#experience)
- [Technical Skills](#technical-skills)
- [Education](#education)
- [Languages](#languages)
- [Interests](#interests)

## Summary

Senior Python backend engineer specializing in distributed systems on AWS. I build FastAPI services and orchestrate wind simulations for wind farms with Apache Airflow and AWS Batch. I have led a team of seven engineers, mentored developers, performed code reviews, and conducted technical interviews.

## Experience

### **Senior Python Backend Engineer** - [Codetiq D.O.O. Belgrade](https://codetiq.io/) | Apr 2026 - Present

- Shape the backend architecture of a wind farm simulation platform built from the ground up
- Build FastAPI services to manage simulation runs, workbooks, and results
- Orchestrate up to 50 concurrent simulations with Apache Airflow and AWS Batch, including failure recovery
- Process simulation files up to 5 GB in minutes and secure access to results in Amazon S3
- Review code and write automated tests for backend services

### **Python Software Developer** - [Red-Black Tree D.O.O.](https://rbt.rs/) | 2022 - Apr 2026

- Built REST APIs on AWS for a UK telemedicine platform serving 65,000+ users
- Led a Scrum team of seven engineers for over a year
- Refactored a Python/Flask monolith and optimized PostgreSQL queries
- Designed distributed job processing pipelines using Redis and RQ

### **Python Developer (Freelance)** - [Astora Technologies D.O.O.](https://astora.rs/) | 2021 - 2022

- Built asynchronous Python services and integrated the Facebook GraphQL and Google Analytics APIs
- Automated browser tasks with Selenium and reverse-engineered APIs
- Developed dashboards and content management systems for data visualization

### **C#/PLC Developer** - [TIM-ING Centar](https://www.tim-ing.com/rs/) | 2021

- Developed a WPF C# application using Kinect 2 SDK and OpenCV for video processing
- Maintained PLC control logic for a 3D industrial bending machine

## Technical Skills

- **Programming languages:** Python, Java, C#, Scala
- **Backend:** FastAPI, Flask, Django, Quart, REST APIs, asynchronous Python
- **Distributed processing:** Apache Airflow, AWS MWAA, AWS Batch, RQ, Celery
- **Cloud and infrastructure:** AWS (S3, RDS, ECS, IAM), Docker, Docker Compose, Linux, Bash
- **Databases and storage:** PostgreSQL, MySQL, SQLite, Redis, MinIO
- **Testing and delivery:** Automated testing, Selenium, deployment automation, Git
- **Additional tools:** PyQt5, OpenCV, Jira, Trello, PyCharm

## Education

### **Master's Degree - Electrical Engineering** | 2025 - 2026

Faculty of Engineering, University of Kragujevac

### **Bachelor's Degree - Electrical Engineering and Computer Science** | 2017 - 2022

Faculty of Engineering, University of Kragujevac

Bachelor’s thesis: Slip Control on a 3D Three-Roll Bending Machine

## Languages

- English - C1
- German - A1

## Interests

Books, motorcycle riding, 3D modeling (SolidWorks), microcontroller programming

## Build both PDFs with XeLaTeX

~~~sh
xelatex -jobname=Mateja_Vujsic_CV mateja_vujsic_CV.tex
xelatex -jobname=Mateja_Vujsic_CV_ATS '\def\ATS{1}\input{mateja_vujsic_CV.tex}'
~~~
