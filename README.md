🌐 Cloud Portfolio Website — AWS S3 Static Hosting + Python Boto3 Automation

This project showcases my personal cloud portfolio website, fully hosted on Amazon S3 and deployed using an automated Python (Boto3) script.
It demonstrates my hands-on experience with AWS services and automation workflows.

🚀 Project Overview

I built a static portfolio website using HTML/CSS and hosted it on Amazon S3 Static Website Hosting.
To make the deployment repeatable and cloud-friendly, I wrote a Python automation script that:

Creates an S3 bucket

Disables block public access

Uploads all website files

Sets correct Content-Type for HTML, CSS, JS, images

Applies a public-read bucket policy

Enables static website hosting

This creates a fully deployed website in one script run.

🔧 Technologies Used

HTML

Amazon S3 (Static Website Hosting)

Python (Boto3)

📁 Project Structure
portfolio-site/
│── index.html
│── image1.jpg
│── image2.jpg
└── upload_script.py

🧠 Features Implemented
✔ AWS S3 Static Website Hosting

Bucket created with correct region

Website hosting enabled

Index document configured

✔ Public Access Configuration

Block Public Access disabled

Public-read bucket policy applied

✔ Python Boto3 Automation

Recursively uploads all files

Automatically detects Content-Type

Configures website hosting

Prints final website URL

▶️ How to Run the Script
1. Install dependencies
pip install boto3

2. Configure AWS Credentials
aws configure

3. Run the deployment script
python upload_script.py


After completion, the script will output your website URL:

http://your-bucket-name.s3-website.region.amazonaws.com