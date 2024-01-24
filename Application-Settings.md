# Modifying Application Settings
All settings/properties for the project are defined in the `src/main/resources/application/properties` file. This file contains general application settings, properties for the S3 bucket, database information, and OAuth credentials. You should modify this file as appropriate to update connection strings and other settings, but do not modify any settings below the indicated line; These settings are required for the project to function. The table below contains a list of all of the settings contained in the application.properties file and their purpose.

**General Application Settings**
| application.properties Setting             | Description                                                                                                                                 | Default Value |
|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|---------------|
| application.title                          | Application title. Used in navigation and other branding locations.                                                                         | Easy Exchange |
| application.admin-auto-create.enable       | Specifies whether or not to automatically create a new admin user when a user logs in that does not have an admin account.                  | false         |
| application.admin-auto-create.default-role | The role to assign to automatically created users if application.admin-auto-create.enable is true. See the [roles page](https://github.com/samgerstner/easy-exchange/wiki/Application-Roles) for more details. | Administrator |
| application.admin-auto-create.enable-api   | Specifies if automatically created users will be granted API access when application.admin-auto-create.enable is true.                      | false         |


**Spring Data Settings**
| application.properties Setting | Description                                                                                                                                                                           | Default Value                             |
|--------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------|
| spring.datasource.url          | The JDBC connection string for the MySQL/MariaDB database. Replace `localhost:8080` with the IP/hostname and port of your server and replace `easy_exchange` with your database name. | jdbc:mysql://localhost:3306/easy_exchange |
| spring.datasource.username     | The username for the MySQL/MariaDB server.                                                                                                                                            | user                                      |
| spring.datasource.password     | The password for the MySQL/MariaDB server.                                                                                                                                            | password                                  |


**AWS Settings**
| application.properties Setting | Description                                                                                  | Default Value |
|--------------------------------|----------------------------------------------------------------------------------------------|---------------|
| aws.access-key                 | The AWS access key ID.                                                                       | accesskey     |
| aws.secret-key                 | The AWS secret key.                                                                          | secretkey     |
| aws.region                     | The AWS region where your S3 bucket is located. See [this page](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.RegionsAndAvailabilityZones.html#Concepts.RegionsAndAvailabilityZones.Regions) for a list of AWS regions. | us-west-2     |
| aws.bucket-name                | The name of your S3 bucket.                                                                  | bucketname    |


**OAuth Settings**
| application.properties Setting                                     | Description                                                                   | Default Value |
|--------------------------------------------------------------------|-------------------------------------------------------------------------------|---------------|
| spring.security.oauth2.client.registration.generic.client-id       | The client ID associated with your OAuth provider.                            | client-id     |
| spring.security.oauth2.client.registration.generic.client-secret   | The client secret associated with your OAuth provider.                        | client-secret |
| spring.security.oauth2.client.registration.generic.scope           | The scopes provided by your OAuth provider. You must provide the email scope. | email         |
| spring.security.oauth2.client.registration..generic.redirect-uri   | The redirect URI of your OAuth provider.                                      |               |
| spring.security.oauth2.client.provider.generic.authorization-uri   | The authorization URI of your OAuth provider.                                 |               |
| spring.security.oauth2.client.provider.generic.token-uri           | The token URI of your OAuth provider.                                         |               |
| spring.security.oauth2.client.provider.generic.user-info-uri       | The user info or well-known URI of your OAuth provider.                       |               |
| spring.security.oauth2.client.provider.generic.user-name-attribute | The OAuth attribute that contains the user's name.                            | name          |
**Note Regarding OAuth Settings:** The above settings will allow you to use any OAuth provider of your choosing. If you are going to use Google or GitHub as your OAuth provider, you can greatly simplify your OAuth settings by replacing the above settings with the following:

**For Google:** `spring.security.oauth2.client.registration.google.client-id` & `spring.security.oauth2.client.registration.google.client-secret`

**For GitHub:** `spring.security.oauth2.client.registration.github.client-id` & `spring.security.oauth2.client.registration.github.client-secret`