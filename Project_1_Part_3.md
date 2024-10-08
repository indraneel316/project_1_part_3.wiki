# **S3 Site Setup and Deployment**

## **Overview**
This overview outlines the steps required to set up and deploy a static website using Amazon S3, including building your project, uploading files, configuring permissions, and enabling static website hosting.

---

## **Table of Contents**

1. [Create and Configure an S3 Bucket](#1-create-and-configure-an-s3-bucket)
2. [Building the Project](#2-building-the-project)
3. [Upload Files to S3](#3-upload-files-to-s3)
4. [Configuring Permissions](#4-configuring-permissions)
5. [Enabling Static Website Hosting](#5-enabling-static-website-hosting)
6. [Access the Hosted Website](#6-access-the-hosted-website)
7. [Video Tutorial](#7-video-tutorial)

---

## **1. Create and Configure an S3 Bucket**

To begin, navigate to the Amazon S3 Console and click **Create Bucket**. Follow these steps:

1. **Bucket Name**: Use `project_1_part_3` as the bucket name.
2. **Region**: Select the AWS region in which you want your site hosted.
3. **Permissions**: Uncheck the option to **Block All Public Access** since the website files will need to be publicly accessible.

After completing these steps, click **Create Bucket**.

---

## **2. Building the Project**

Once the project is ready, generate the production-ready files by running the appropriate build command. This will create a `build/` directory containing all the necessary static files for deployment.

---

## **3. Upload Files to S3**

After building the project, upload the contents of the `build/` directory to your S3 bucket:

1. Open your bucket `project_1_part_3` in the **S3 Console**.
2. Use the **Upload** button to add your files and folders.
3. Ensure that the folder structure is preserved during the upload process.

#### Screenshots of the Upload:

- **Root Folder**:  
  ![S3 Root Folder](https://github.com/user-attachments/assets/3fdb9897-2067-4ddf-bf9c-3e01e0aad459)

- **Subfolder**:  
  ![S3 Subfolder](https://github.com/user-attachments/assets/667b6e0d-2ec3-4173-8e17-0d4ad3c377b5)

---

## **4. Configuring Permissions**

To make your website publicly accessible, you need to set up a **Bucket Policy** that allows public access to the files:

1. Go to your bucket `project_1_part_3` and navigate to the **Permissions** tab.
2. Under **Bucket Policy**, add the following policy:

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::project_1_part_3/*"
    }
  ]
}

This policy grants read-only access to everyone for the objects stored in your bucket.

#### Permissions Screenshot:
![S3 Permissions Page](https://github.com/user-attachments/assets/f3828fa2-2120-4986-91f2-1e2224b57e1c)

---

## **5. Enabling Static Website Hosting**

Next, you need to configure your S3 bucket to serve static website files:

1. Navigate to the **Properties** tab of your bucket.
2. Scroll down to **Static Website Hosting**.
3. Enable **Static Website Hosting** and set the **Index Document** to `index.html`. You may also specify an **Error Document** such as `404.html` if needed.

Once this is set, the S3 bucket will automatically host your static files.

#### Properties Screenshot:
![S3 Properties Page](https://github.com/user-attachments/assets/2893fb92-b965-43bf-b166-668f010e7cd5)

---

## **6. Access the Hosted Website**

After enabling static website hosting, AWS will provide an **Endpoint URL** under the **Static Website Hosting** section in the **Properties** tab. This URL is where your static website will be accessible.

#### Hosted Website Example:
![S3 Hosted Web Page](https://github.com/user-attachments/assets/02bb3953-7b14-4c27-b999-0ec0cbc99b68)

---

## **7. Video Tutorial**

For more guidance on deploying a static website to S3, you can follow along with this video tutorial:

[![Watch the video](https://img.youtube.com/vi/VIDEO_ID/maxresdefault.jpg)](https://www.youtube.com/watch?v=VIDEO_ID)

---

This overview covers the steps required to set up and deploy a static website using Amazon S3, including file uploads, permissions configuration, and enabling static website hosting. Following these steps will make your static site available via the generated S3 endpoint.
