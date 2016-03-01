### Development Environment 
The development environment is setup specifically to be

 * Easy to install and tear down
 * Platform independent
 * Easy to configure
 * Secure
 * Reusable and adaptable

To do this, we use VMs we start and configure with [Vagrant](https://www.vagrantup.com/). We use shell scripts to provision our VM as needed so that these scripts can be run as needed on any system trying to similarly set things up. Any changes made to this scripts can be easily rerun on demand by developers as needed. In addition, vagrant provides command-line access to the VMs so that any extra developer specific configuration can be performed and needed.

## Scripts

The following scripts are run when a VM is being spun up

Script | Description | Runs on Vagrant | Runs on CircleCI
---: | --- | :---: | :---:
`install-deps.sh` | Installs dependencies through `apt-get`, `pip` and `gem`. Also installs GAE and Google Cloud SDK |  :ballot_box_with_check: | :ballot_box_with_check: 
`create-database.sh` | Sets up the MySQL root user, password and database | :ballot_box_with_check: | :x:
`database-setup.sh` | Run migrations, fills tables with any necessary data, sets up Social App login | :ballot_box_with_check: | :ballot_box_with_check: 
`vagrant-server-start.sh` | Starts SASS compiler for development | :ballot_box_with_check: | :x:
`vagrant-set-env.sh` | Sets vagrant environment variables for development | :ballot_box_with_check: | :x:
`python-su.sh` | Sudo wrapper for python for development | :ballot_box_with_check: | :x:
`gcloud_authenticate.sh` | Authenticate the system with gcloud for API use | :x: | :ballot_box_with_check:
`gcloud-pull-staging-files.sh` | Pull down files needed to deploy to staging | :x: | :ballot_box_with_check:

## Environment Variables

The system uses environment variables to control the components, configure the system, and store information like database configuration securely. Environment variables can either be set on the system, or by using a `.env` file in the project root folder. You can use the `sample.env` file as a base for learning the format of the `.env` file, but in general it is simply `KEY=VALUE`, and one to a line.

Below are the environment variables and what they are needed for.

### Common Environment Variables

Variable | Description
---: | ---
`MYSQL_ROOT_PASSWORD` | Root Password. Used during setup of system in scripts
`GCLOUD_PROJECT_ID` | Project ID as defined by Google Cloud. Used during both setup and run of the system
`GCLOUD_PROJECT_NAME` | Name of the Google Cloud Project. Also used for Big Query project name
`DJANGO_SECRET_KEY` | A secret key for Django to use. Used while running
`BASE_URL` | Base URL for the system
`API_URL` | API URL for the system
`DATABASE_HOST` | IP or Hostname for the Database
`DATABASE_NAME` | Name of the database to store data
`DATABASE_USER` | User to use to login to the database
`DATABASE_PASSWORD` | Database user's password
`SUPERUSER_USERNAME` | Name of the superuser, which is used to access the admin page
`SUPERUSER_PASSWORD` | Default password for the superuser. Only used for setup
`GOOGLE_CLIENT_ID` | Google Cloud Credentials Client ID
`GOOGLE_CLIENT_SECRET` | Google Cloud Credentials Client Secret


### Deployed Environment Variables

Variable | Description
---: | ---
`GOOGLE_APPLICATION_CREDENTIALS` | Filepath location of the privatekey.json file
`DB_SSL_CA` | Filepath location of the database server's `server-ca.pem` file
`DB_SSL_CERT` | Filepath location of the database server's `client-cert.pem` file
`DB_SSL_KEY` | Filepath location of the database server's `client-key.pem` file

### Other Environment Variables

Variable | Description | Default
---: | --- | ---
`BIGQUERY_PROJECT_ID` | Project ID for the Google Big Query data | `GCLOUD_PROJECT_ID`
`BIGQUERY_DATASET` | The Dataset for the open tcga data on big query
`BIGQUERY_PROJECT_NAME` | The Project name for the BigQuery project
`BASE_URL` | Base URL for the cloud project. | http://isb-cgc.appspot.com/
`API_URL` | API URL for the cloud project. | https://api-dot-isb-cgc.appspot.com/
`COHORT_DATASET_ID` | BigQuery dataset for storing cohorts | cohort_dataset
`BIGQUERY_COHORT_TABLE_ID` | BigQuery table for storing cohorts. For projects with multiple developers, set up a BQ table for each developer <br> *Note: We need to pull BQ tables into local environments to deprecate this* | developer_cohorts
`SUPERUSER_USERNAME` | Username of the superuser | isb
`SUPERUSER_PASSWORD` | Password of the superuser | --
`DATABASE_ENGINE` | Engine to use for the DB connection | django.db.backends.mysql
`DATABASE_PORT` | Port on the `DATABASE_HOST` to connect to | 3306

### Production Environment Variables

Name | Description
--- | ---
`ALLOWED_HOST` | Allowed URL that can be used to access the site (only works if DEBUG is not turned on)
`DEBUG` | Turn on DEBUG for Django

`REQUEST_PROJECT_EMAIL` | Email to send to when a user requests a Google Porject
`USE_CLOUD_STORAGE` | Boolean flag as to whether or not to use cloud storage
`GOOGLE_STORAGE_BUCKET` | Bucket to use by default when uploading things to storage
`MEDIA_FOLDER` | Folder to upload to. Used whether or not cloud storage is on. Defaults to `uploads/`
`PROCESSING_ENABLED` | Boolean flag to turn on/off User Data Upload processing
`PROCESSING_JENKINS_URL` | URL to the jenkins instance used to do user data processing
`PROCESSING_JENKINS_PROJECT` | Name of the project in Jenkins to trigger when processing user data
`PROCESSING_JENKINS_USER` | User to use to login to Jenkins for triggering processing user data
`PROCESSING_JENKINS_PASSWORD` | Password for Jenkins user used for triggering processing user data
`NIH_AUTH_ON` | Flag to enable/disable NIH authentication

### Usage Variables
Name | Description
--- | ---
`CLOUD_COHORT_TABLE` | ????
`SITE_GOOGLE_TAG_MANAGER_ID` | The google tag manager id that is used to monitor the usage of the site
`ENFORCE_USER_STORAGE_SIZE` | Boolean to indicate whether to restrict the amount of data uploaded by each user
`USER_STORAGE_LIMIT_BYTES` | If user upload restrictions are enabled then this indicates the default allotment of space for each user
`FORCE_SINGLE_GOOGLE_ACCOUNT` | If True all users will upload to a single google project specified in the .env file

### Basespace Integration
Name | Description
--- | ---
`BASESPACE_APP_ID` | ID of the basespace app that integrates with this site
`BASESPACE_APP_SECRET` | the basespace app secret
`BASESPACE_API_URL` | the url to the basespace api
`BASESPACE_API_DOMAIN` | the url domain of the basespace api
`BASESPACE_AUTH_URL` | the url of the basespace authentication to request an authentication token
`BASESPACE_REDIRECT_URL` | the url to confirm finish of the data import

### Email Variables
Name | Description
--- | ---
`DEFAULT_FROM_EMAIL` | email from which support requests will be sent from
`HELP_EMAIL` | the email that support requests will be sent to

The `sample.env` file can be used for default development settings. In our `.env` file for our staging server, **we added all of the above variables**.

### Adding Environment Variables

If you want to setup a configuration in the system of something, you should do so through environment variables. Names should be descriptive and unique enough to distinguish settings from one another. Also, whenever possible, Environment variables should be used in favor of configuration that duplicates types of data. For example, you should avoid have `DATABASE_HOST` and `CLOUD_DATABASE_HOST` unless both will be need simultaneously. If you only need one for a particular environment, it should be changed via the environment variables.

Any settings that are commonly needed for development purposes should be included in the `sample.env` file in the root.

## VM Environment

The VM is running Ubuntu 14.04 and forwards ports 8000 and 8080. It also add the project directory and the projects parent directory to the VM as shared folders so that development can be done seamlessly.

## Log Files

Log files will be placed in the parent directory of the root machine. The following files will have the following output.

File | Description
---: | ---
`outputSASS.log` | SASS output logs
`errorSASS.log` | SASS compile errors