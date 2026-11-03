# Getting Started

In this tutorial we will show how easy you can add user registration and authentication to your application using open web services in [Eyevinn Open Source Cloud](https://www.osaas.io).

**Storage:** up to 10 GiB per instance.

### Prerequisites

- An Eyevinn Open Source Cloud account. [Sign up here for free](https://app.osaas.io).
- Email service for sending email verification codes. In this example we will use the [fake SMTP service](https://ethereal.email).

## Step 1: Create the user database

Login and navigate to the [CouchDB service](https://app.osaas.io/dashboard/service/apache-couchdb) in Eyevinn Open Source Cloud web console. Create a new couchdb instance.

![Create CouchDB](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/98p9lbir5c2sxuaolhwy.png)

Click on the instance card and open the web user interface for the database. In the user interface create a database that we can call `users`.

![User database](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/bxmvhig9f6jb1wfhae77.png)

Note down the URL to the database instance, in our example it is `https://eyevinnlab-blog.apache-couchdb.auto.prod-se.osaas.io`.

## Step 2 (optional): Setup a fake SMTP mailer

For the purpose of you to be able to follow this example without having access to a real SMTP server for outgoing email you can create a fake SMTP mailer at [Ethereal Email](https://ethereal.email/).

Create an account and note down the SMTP settings generated.

![Fake SMTP mailer](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/jd5acews6gkwz7rs0ok9.png)

## Step 3: Launch password authentication service

Now navigate to the [OpenAuth Password](https://app.osaas.io/dashboard/service/eyevinn-openauth-pwd) open web service and press "Create authservice".

Enter the following in the create dialog:

- Name: `blog`
- UserDbUrl: `https://<db-user>:<db-password>@<db-url>/<db-name>` where `<db-url>` is the hostname for the database instance you created and `<db-name>` the name of the database you created. In this example this is `https://admin:secret@eyevinnlab-blog.apache-couchdb.auto.prod-se.osaas.io/users`
- SmtpMailerUrl: `smtp://<smtp-user>:<smtp-password>@<smtp-host>:<smtp-port>`. In our example with a fake SMTP mailer we have `smtp://giovani.sporer@ethereal.email:NSjjETSjAYD7vKECF9@smtp.ethereal.email:587`

![Create password auth service](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/oh6snzwcukng10xi70ju.png)

Note down the URL to the password authentication service available on the instance card. In our example it is `https://eyevinnlab-blog.eyevinn-openauth-pwd.auto.prod-se.osaas.io`.

## Step 4: Develop a simple NextJS application

Now we will develop a simple NextJS application to verify that it works. It is based on the example application found in the [OpenAuth GitHub repository](https://github.com/openauthjs/openauth/tree/master/examples/client/nextjs).

Clone the OpenAuth repository.

```bash
% git clone git@github.com:openauthjs/openauth.git 
```

Create a project folder for your application and copy the example code from the OpenAuth repository.

```bash
% mkdir my-app
% cd my-app
% cp -r ../openauth/examples/client/nextjs/* .
```

As we copied this example from a mono repo we need to uninstall the referenced openauth library and install the published package instead.

```bash
% npm uninstall @openauthjs/openauth 
% npm install --save @openauthjs/openauth
```

Install the other dependencies.

```bash
% npm install
```

Open the file `app/auth.ts` and replace the following in the file

```javascript
export { subjects } from "../../../subjects"
```

with

```javascript
import { createSubjects } from "@openauthjs/openauth/subject"
import { object, string } from 'valibot';

export const subjects = createSubjects({
  user: object({
    userId: string()
  })
});
```

Open the file `app/page.tsx` and change the following line:

```javascript
  Logged in as <code>{subject.properties.id}</code>.
```

to

```javascript
  Logged in as <code>{subject.properties.userId}</code>.
```

Then change the `issuer` URL `http://localhost:3000` to the URL to the password authentication service you created, as in this example:

```javascript
export const client = createClient({
  clientID: "nextjs",
  issuer: "https://eyevinnlab-blog.eyevinn-openauth-pwd.auto.prod-se.osaas.io",
})
```

Install the `valibot` dependency.

```bash
% npm install --save valibot
```

Now we can run the development server.

```bash
% npm run dev
```

Open your web browser and go to `http://localhost:3000` and you will see the following.

![NextJS auth example](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/1icfmbeqevr8kqynni8m.png)

Click on the Login with OpenAuth button.

Create a new account by clicking on the link Register.

![Register account](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/57wh7u1s6n0w6u0snzud.png)

Enter an email and password.

![Entered email and password](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/u2ctxp0htnkds17gj3hr.png)

Go your inbox in the fake SMTP mailer (or a real one if you are using a real emailer).

![Fake emailer](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/p9qtdsrrrmfggmf0hzkg.png)

Enter the code you received in the email.

![Entered code](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/3wb5ksnl7aw5l0vk1q25.png)

A new user has now been created and we can verify that it is in our database.

![User entered in database](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/t89k0w4zy3di83effv40.png)

And you are also logged in to the application.

![Registered user](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/94fepnu97zz35m2zyrcj.png)

Now we can press Logout and verify that we can login with the password we created.

![Login](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/55zntsss4kgv32x0l2dy.png)

And we are back in!

![Logged in yes](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/ykh0grnhfw7f6nh0bx5k.png)

We can also verify that we can handle users that forgot their password. Press link Forgot password and enter the email. 

![Enter email](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/v2yhrx0zp83uvfde1c6n.png)

Check the inbox for the code and enter it.

![Entered code](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/hxcfdc3s5oh7qwd1oyho.png)

