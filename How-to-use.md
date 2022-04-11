# Front-End

## How to install and run
1.  Install Node.js
   <br>`nodejs.org/ko/download/`

2.  Open the Terminal(Command Prompt, Powershell, ...) and move directory to project’s FE directory

3.  Check the version of Node.js
   <br> `> node –v`

4.  Check the version of npm
   <br>`> npm –v`

5.  Install vue.js
   <br>`> npm install vue`

6.  Install dependencies of Mystyle
   <br>`> npm install`

7.  Start Frontend
   <br>`> npm run serve`

8.  Connect to Mystyle Web Site (Depend on environment)
   <br>`http://localhost:8080/`

***

## Login & Register

It's free to look around clothes on the web page,
but login is essential for the function of virtual fitting system.

When signing up as a member, you can make virtual mannequins similar to your body.

## Make own mannequin
Make your own mannequin similar to your body using several slider bars that can control body figure values.

Membership registration is complete when you complete your mannequin.

![register](https://user-images.githubusercontent.com/76082792/145706849-d50df137-cf4f-45c1-9766-25e90c8e61ea.png)

***


## Look around at the clothes

Filter into several categories and look around to see if there are clothes you want.

The filtering list includes "All", "Men", "Woman", "Top", and "Bottom".

When you select a category, request it from the server and the server shows you the product list.

![image](https://user-images.githubusercontent.com/76082792/145706881-699ef095-c8da-4c64-82e8-e4771b4fae0d.png)


You can check detailed information such as 3d models and images of the product on the product information page.

If you want a product, you can choose and save the size.

![image](https://user-images.githubusercontent.com/76082792/145706895-73ff6340-55da-45fd-8e8f-ef9dbdbce4de.png)

***

## Virtual Fitting System

You can look around the clothes you saved or you can look at them separately(top, bottom).

If you select one top and one bottom you want to try on, your mannequin in that outfit will be rendered 3D on the screen.

Use the mouse to rotate the mannequin to check the fitted clothes.

![image](https://user-images.githubusercontent.com/76082792/145707194-73486cbc-3b5e-4892-ae54-3f22182ef7f7.png)
![image](https://user-images.githubusercontent.com/76082792/145707172-4987ce0f-4a9c-4885-bd70-3700b5691f53.png)
***

## Video Link

Proposal Video

[![image](https://user-images.githubusercontent.com/76082792/145707260-5cc8ae68-2e26-416d-94c6-21669c6aebde.png)](https://youtu.be/EJ-sbaZNy8U)

Demo Video

[![image](https://user-images.githubusercontent.com/76082792/145707272-3ecb633e-89c7-42c0-be98-b51696e15cab.png)](https://youtu.be/OCAQw_VVRME)

***

# Back-End


## How to install and run

1. Prepare server environment
In this project we used AWS EC2, MySQL. You can just use localhost.

2. Install Node.js
<br>`nodejs.org/ko/download/`

3. Check version of Node.js
<br> `> node –v`

4. Set project settings
<br> `> npm init`

5. Install Express.js
<br> `> npm install express --save`

6. Connect DB
<br> Create database.js in /config.
<br> Import mysql and createPool with required information(host, user, port, database)

7. Create Secret.js
<br> Use Secret key to encode user password.

8. Create S3.js
<br> Connect S3 to store and manage file(obj).
<br> Needs Secret key and client id to connect S3.

9. Start Server
<br> `> node index.js`

10. Test APIs
<br> `> https://IP address(localhost):port/app/test`

## API List
In order to efficiently manage database including user information, clothes information, and clothes 3d model, we built our own server, using Aws cloud service, EC2. Mysql was used for db management, and node.js and express framework were used for backend logic.
<br/>
<p align="left">
<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=Node.js&logoColor=white">
<img src="https://img.shields.io/badge/mysql-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
<img src="https://img.shields.io/badge/aws-232F3E?style=for-the-badge&logo=aws&logoColor=white">
<img src="https://img.shields.io/badge/linux-FCC624?style=for-the-badge&logo=linux&logoColor=black">
</p>

![api](https://user-images.githubusercontent.com/80459739/162673418-53453409-86b2-4b55-8adf-20a5a3fbc459.png)

## DB Structure
![dbs](https://user-images.githubusercontent.com/80459739/162674350-5711885a-25dc-4a4a-81aa-5a212b756cc6.png)
