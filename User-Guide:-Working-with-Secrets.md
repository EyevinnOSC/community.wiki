# Working with Secrets

When creating an instance of a service in [Open Source Cloud](https://app.osaas.io) you can provide the instance with parameters. What type of parameters you provide is specific to the service. If a parameter contains sensitive information such as access keys or passwords you don't want to enter them in clear text, and to avoid this we provide the possibility to enter a reference to a Service Secret instead.

## What is a Service Secret?

A Service Secret is specific to each service and cannot be shared among the services. You can create and update a secret but once created there is no way to see that the secret contains. To provide the contents of a secret to an instance parameter you refer to it using double curly brackets. For example a secret named `mysecret` is referenced as `{{secrets.mysecret}}`.

## Creating a secret

A user with the tenant administration role can create and modify secrets. For this user there is a tab called "Service Secret" on the service page.

![Skärmavbild 2025-05-26 kl  17 13 50](https://github.com/user-attachments/assets/3cd84a6b-36cc-49a2-9105-339740be0cc2)

To create a new secret click on the button "New Secret".

![Skärmavbild 2025-05-26 kl  17 14 43](https://github.com/user-attachments/assets/0baa10fd-da87-48c4-ad26-9addedb2b356)

Enter a name of the secret, for example `mysecret` and enter the secret value. Click on the eye icon to display what you have entered. Once saved it will not be visible anymore.

![Skärmavbild 2025-05-26 kl  17 16 11](https://github.com/user-attachments/assets/13019dec-566f-4ee8-887b-e977a11d5a2c)

Now press button "Create Secret" to close the modal and save the secret.

![Skärmavbild 2025-05-26 kl  17 16 50](https://github.com/user-attachments/assets/5bd55e7f-f4d9-41dc-ac10-2776874973c6)

The secret you created is now available in the list of secrets for this service.

## Modify a secret

There is no way to actually see the secret but you can modify and change it. Click on the button Edit in the secrets table.

![Skärmavbild 2025-05-26 kl  17 18 35](https://github.com/user-attachments/assets/e27aec55-c78f-4e02-bc71-7fb344f0d716)

The same dialog is opened with the difference is that you cannot change the name of the secret. Enter the new value and click on Update Secret to save.

## Refer to a secret

Now when you want to provide the instance parameters you can refer to the secrets you created. Either manually by entering the curly brackets or pressing the key button and get a list of secrets to choose from.

![Skärmavbild 2025-05-26 kl  17 20 53](https://github.com/user-attachments/assets/d03e7f40-53a2-4205-b2cb-ac2a404a429f)

Providing instance parameters as secrets may now look like this.

![Skärmavbild 2025-05-26 kl  17 20 19](https://github.com/user-attachments/assets/d390b86c-3a8d-4a99-8f1d-a1559ea98f43)

## Refer to a secret in CLI

When using the Open Source Cloud CLI you can also refer to a secret when creating an instance. For example if you have stored the admin password for your couchdb instance in a secret called `mysecret` you would refer to it the following way when creating the CouchDB instance using the CLI.

```
% npx -y @osaas/cli create apache-couchdb mydb -o AdminPassword="{{secrets.mysecret}}"