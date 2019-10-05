# Installation instruction

Open the files in your web browser by typing "http://localhost/sudo-su"

The automated installer will guide you through the setup step by step.

**Step1: Choose New Installation**

Click on the "New Installation"

(Step1 Image)

**Step2: System Requirements**

The installer will automatically check for the system requirement and let you know for resolve the issue accordingly.

(Step2 Image)

**Step3: Database Connection**

you will be asked to provide MySQL connection information. Keep the Server Input field as
“localhost”. openSIS is designed to be installed only on localhost. If you use any IP Address viz.
127.0.0.1 it will not install.

Provide the admin username and password for MySQL so the application can connect to MySQL
database.

(Step3 Image)

Note: Remember that if you provided wrong details for MySQL connection in Step 3, you will be
redirected to an error page. Click “Retry” and provide the correct connection
information.

**Step4: Database Creation**

Here you will need to enter the name for the database you want to use for openSIS. The system defaults to openSIS; you can leave it as is or give a different name.

(Step4 Image)

If you already have created a database and trying to install it again, then check the “Remove data from
existing database” option to remove the old database.

**Step5: College Information**

In Step 5, provide the College name, begin date and end date of the College year that you are creating.
You can also check the “Install with sample school data” option to install the sample school. 

(Step5 Image)

The data in the sample school will act as a guide to help you configure your own College properly.

**Step6: Site Admin Account Setup**

In Step 6, enter Administrator’s First Name, Last Name, Username and Password you would like to use
for administering openSIS. Password must have a number and special character.

(Step6 Image)

**Step7: Complete**

Finally you have your application setup and ready to use. Click on the login button and login to the
application using the administrator Username/Password you provided during installation in step 6.

(AllDone Image)

(Login Image)

Congratulations! You have successfully installed openSIS.


**Note**

As a security measure, the install folder will be deleted automatically after the installation. If you
need to re-install openSIS, please clone the file again.

