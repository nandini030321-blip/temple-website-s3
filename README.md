\# 🛕 Temple Website – Static Website Hosting on Amazon S3



This project is a \*\*multi-page Temple Website\*\* hosted on \*\*Amazon S3\*\* using S3 Static Website Hosting.  

The website includes pages like \*\*Home\*\*, \*\*About\*\*, \*\*Poojas\*\*, \*\*Booking\*\*, and \*\*Contact\*\*, along with an \*\*Images folder\*\* and supporting assets.



---



\###  Project Folder Structure



temple-website/

├── home.html

├── about.html

├── pojas.html

├── booking.html

├── contact.html

└── images/

&nbsp;   ├── temple1.jpg

&nbsp;   ├── temple2.jpg

&nbsp;   └── ...



---





---



\### Project Goal



Host a \*\*static website\*\* on \*\*Amazon S3\*\* and configure S3 static hosting to serve HTML pages publicly.



---



\### Features



* Multi-page HTML website  
* Hosted entirely on Amazon S3  
* Public access with S3 bucket policy  
* Static website endpoint  
* Image \& asset hosting inside S3  
* Professional folder structure for GitHub  
* Resume-ready cloud project  



---



\### AWS Services Used



| Service                      |  Purpose                                      |

|------------------------------|-----------------------------------------------|

| Amazon S3                    | Stores website files \& enables static hosting |

| S3 Public Bucket Policy      | Allows public read access to website content |

| S3 Website Endpoint          | URL to access the hosted website |

| S3 Versioning (optional)     | Keeps old versions of files |



---



\##### Step-by-Step Deployment Guide (S3 Only)



\### Step 1: Create an S3 Bucket

1.Go to AWS Console → S3

2.Click Create Bucket

3.Bucket name example: `fulltemple-website`

4.Region: choose closest (e.g., ap-south-1 Mumbai)

5.Uncheck Block all public access

6.Enable Versioning (recommended)

7.Click Create Bucket



---



\### Step 2: Upload Website Files

1.Open your bucket → Click Upload

2.Upload the entire temple-website folder:

&nbsp;  - HTML files  

&nbsp;  - CSS  

&nbsp;  - JS  

&nbsp;  - images/ folder  

3.Click Upload





---





\### Step 3:Enable Static Website Hosting

1.Go to your bucket → Properties

2.Scroll down to Static website hosting

3.Choose Enable

4.Set:

&nbsp;  - Index document:home.html

&nbsp;  - Error document:home.html or error.html (optional)

5.Save changes

6.Copy the S3 Website Endpoint URL → Example:

&nbsp; https://fulltemple-website.s3.ap-south-1.amazonaws.com/about.html





---





\### Step 4:Add Public Bucket Policy

1.Go to Permissions → Bucket Policy

2.Paste this (replace `fulltemple-website` with your bucket name):



json



{

&nbsp;   "Version": "2012-10-17",

&nbsp;   "Statement": \[

&nbsp;       {

&nbsp;           "Sid": "PublicReadGetObject",

&nbsp;           "Effect": "Allow",

&nbsp;           "Principal": "\*",

&nbsp;           "Action": "s3:GetObject",

&nbsp;           "Resource": "arn:aws:s3:::fulltemple-website/\*"

&nbsp;       }

&nbsp;   ]

}



3\.Save the policy

Your website is now public and live.





---





\### Step 5:Test Your Website

Open the S3 Website URL in browser:

https://fulltemple-website.s3.ap-south-1.amazonaws.com/contact.html





Check each page:

* home.html
* about.html
* pojas.html
* booking.html
* contact.html
* images loading
* CSS styling working



