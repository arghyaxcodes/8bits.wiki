We are ready to start development on our back end, but we need to decide how we are going to store links.

We can't store them in memory because serverless apps are shut down after their execution. This means that our links will be gone immediately after their creation.

One of the options is to use a cloud database service. In this tutorial, we will use MongoDB because it doesn't generate overhead on the developer side. We need to create a database and immediately we can store data there. No need to define table schemas and sophisticated configurations.

I decided to host our database on MongoDB Atlas because they give us our first database for free.

The process of creating your account is very intuitive, so I skipped that part. The instructions start after you login into your account, and you can see an empty database dashboard. It's supposed to look like the below, and you need to click on the "Build a Cluster" button:

![image](https://user-images.githubusercontent.com/71373838/169619181-c83cf22b-ec47-449f-8b1a-47722c5ac13c.png)

And we will create a free shared cluster:

![image](https://user-images.githubusercontent.com/71373838/169619215-9642792d-949d-422f-a1f8-c33db2c81c38.png)

We will host our web app in Vercel. I did some quick research, and I found out that Vercel hosts my other free apps in California. So I needed to find the closest cluster to that location. And I found out they have a cluster hosted at Microsoft Azure in California.

That's the main reason I chose them, since it's important to reduce latency. If you want to host it somewhere else you should choose the closest cluster location to your hosting.

Now you need to click on the three buttons. Please follow the same order as below:

![image](https://user-images.githubusercontent.com/71373838/169619235-919ee43f-a09d-4737-995d-e713cd7a95e3.png)

It will take up to three minutes to create your cluster. Meanwhile, let's create a database user. Just click on the "Database Access" link on the right-hand side:

![image](https://user-images.githubusercontent.com/71373838/169619248-aa54c36d-aa6d-40b1-b38e-48096a5101f7.png)

Now we need to click on the "Add New Database User" button:

![image](https://user-images.githubusercontent.com/71373838/169619272-6f2d4f3d-5abb-4429-97f9-7cf7a9301e53.png)

We need to fill out the simple form. Let's choose "Password" as the authentication method. Fill in your username, password (we will need it later so please write it down somewhere). Once you are done with the form, click on the "Add User" button:

![image](https://user-images.githubusercontent.com/71373838/169619339-c307e68f-3e62-43f7-9041-81011d1bedcc.png)

Now we can copy the connection string to our database. We need to click on the "Connect" button.

![image](https://user-images.githubusercontent.com/71373838/169619355-67c2856a-7938-4ce9-bb5a-05d34b498c05.png)

Select "Connect your application":

![image](https://user-images.githubusercontent.com/71373838/169619375-0a655aff-5f00-4897-b6b9-04e2fbacc86e.png)

And now we can copy our connection string:
![image](https://user-images.githubusercontent.com/71373838/169619397-51fd8fdd-376a-4599-aa4c-6703eceb7556.png)



