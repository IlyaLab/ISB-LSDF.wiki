
<a id="env"></a>
# Environment Variables

### Env File

Added environment variables that go in the `.env` file

Name | Description
--- | ---
`DEBUG` | Turn on DEBUG for Django
`ALLOWED_HOST` | Allowed URL that can be used to access the site (only works if DEBUG is not turned on)
`GCLOUD_PROJECT_NAME` | Name of the Google Cloud Project. Also used for Big Query project name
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

The `sample.env` file can be used for default development settings. In our `.env` file for our staging server, **we added all of the above variables**.
