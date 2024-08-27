
# **Host a Website on Amazon S3**
![name](https://github.com/user-attachments/assets/d90d02df-839a-4291-9d8a-de343e2923dd)

![1](https://github.com/user-attachments/assets/1c1f7edd-8571-410c-ae9c-504c2263f6d5)

## **Introducing Today's Project!**

**What is Amazon S3**
Amazon S3 is a scalable cloud storage service that securely stores and retrieves data. It of ers high durability and availability, making it ideal for backups, archiving, and hosting static websites with a pay as you go pricing model.


**How I used Amazon S3 in this project**
In this project, I utilized Amazon S3 to host the static website.


One thing I didn't expect in this project was...
I did not expect the Static website hosting on AWS S3 will be that easy.


This project took me...
It took me about an hour



## **How I Set Up an S3 Bucket**

Creating an S3 bucket took me about 10 minutes.


The Region I picked for my S3 bucket was Asia Pacific (Mumbai) ap-south-1 because it was the nearest in the listed regions.


S3 bucket names are globally unique! This means after you create a bucket
,no other AWS account in the entire world can use your bucket's name unless you delete the bucket.



![2](https://github.com/user-attachments/assets/0b14a0f4-5e34-4225-b114-dca47b6be03d)


## **Upload Website Files to S3**

index.html and image assets
'I uploaded two files to my S3 bucket - they were: 1. index.html 2. NextWork - Everyone should be in a job they love_files/


Both files are necessary for this project as one the file is html file which is for user or the user file and another file contain the website assets.

![3](https://github.com/user-attachments/assets/3d084d4a-cc6d-4e67-b1d5-26310a394a52)


## **Static Website Hosting on S3**

Website hosting means it provides the server space and technology needed to store and serve your websiteʼs files online. It ensures your site is accessible to visitors through the internet.


To enable website hosting with my S3 bucket, I configure it for "Static website hosting" in the S3 properties and set the appropriate index.


### **Access Control Lists ACL**
An ACL is a set of rules that decides who can get access to a resource. Enabling ACLs in this S3 setup lets you control who can access and do things with the objects you upload into your bucket. I enabled it.



## **Bucket Endpoints**

Once static website is enabled, S3 produces a bucket endpoint URL, which is the web address provided by Amazon S3 for accessing the static website content hosted in your S3 bucket.

![4](https://github.com/user-attachments/assets/ee52bce6-7738-4496-935e-49cf6fa3c3fb)


## **An error!**

When I first visited the bucket endpoint URL, I saw an '403 Forbidden' error means that you don't have the permissions to view a file or resource on a website.


The reason for this error was that you don't have the permissions to view a file or resource on a website
![5](https://github.com/user-attachments/assets/9c5dcc66-2578-4d2b-bead-90eac4b32f71)


## **Success!**

To resolve this connection error, I select both the checkboxes of the objects, selected the Action tab and selected the option as 'Make public using ACL'.


![Successful_Webpage](https://github.com/user-attachments/assets/476f4f2f-0b2c-4e88-8087-ac3a14ed6473)

