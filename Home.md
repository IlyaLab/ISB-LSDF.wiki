# Overview

[![Circle CI](https://circleci.com/gh/BlinkUX/ISB-CGC/tree/blink-pr.svg?style=svg)](https://circleci.com/gh/BlinkUX/ISB-CGC/tree/blink-pr) | [Staging Site](https://mvm-dot-lsdf-cgc.appspot.com/)

#### Table of Contents

 1. [Environment Variables](#env)
 2. [Admin Setup](#admin)
 2. [SASS, SCSS, and Styling](#sass)
 3. [Templates](#templates)
 4. [Jenkins](#jenkins)
 
---

This is the implementation of the workflows and mocks created by Heidi. This work includes implementations of workbooks, projects, and favorites, as well as UI updates, and dev-ops tweaks and improvements.

Because of the size of this change, I've included a list of files that we changed. To get a further idea of the contents of this change, you should be able to run `git diff --stat -p --minimal master..<BLINK_REMOTE>/blink-pr` where `<BLINK_REMOTE>` is a reference to the Blink UX remote repository.

### Files Changed

File | Changes | Notes
---: | :---: |  ---
 Dockerfile                                         |    4 +- | 
 GenespotRE/secret_settings.py                      |   17 +- | [See Environment Variables](#env)
 GenespotRE/settings.py                             |   29 +- | 
 GenespotRE/templatetags/custom_tags.py             |   16 +- | 
 GenespotRE/urls.py                                 |   21 +- | 
 GenespotRE/views.py                                |   18 +- | 
 Gulpfile.js                                        |   36 +  | [See SASS Notes](#sass)
 README.md                                          |    3 +- | 
 accounts/admin.py                                  |   11 +- | 
 accounts/models.py                                 |   15 +- | 
 api/api_helpers.py                                 |    2 +- | 
 api/data_access.py                                 |   12 +- | 
 api/metadata.py                                    |    2 -  | 
 app.yaml                                           |    9 +- | 
 blink_sass/                                        |  Added  | [See SASS Notes](#sass)
 blink_sass/vendor/                                 |  Added  | Mostly Bootstrap
 bq_data_access/clinical_data.py                    |    3 +- | 
 bq_data_access/data_access.py                      |    2 -  | 
 circle.yml                                         |    2 +- | 
 cohorts/models.py                                  |   24 +- | 
 cohorts/templatetags/\_\_init\_\_.py               |    0    | 
 cohorts/templatetags/cohort_filters.py             |    6 +  | 
 cohorts/tests.py                                   |    3 +- | 
 cohorts/urls.py                                    |    4 +- | 
 cohorts/views.py                                   |   73 +- | 
 data\_upload/\_\_init\_\_.py                       |    0    | 
 data_upload/models.py                              |   67 +  | 
 data_upload/service.py                             |   43 +  | 
 data_upload/urls.py                                |    6 +  | 
 genes/\_\_init\_\_.py                              |    0    | 
 genes/models.py                                    |   53 +  | 
 genes/urls.py                                      |   11 +  | 
 genes/views.py                                     |   81 +  | 
 google_helpers/cloud_file_storage.py               |   50 +  | 
 google_helpers/storage_service.py                  |   12 +- | 
 manage.py                                          |    0    | 
 package.json                                       |   21 +  | [See SASS Notes](#sass)
 projects/\_\_init\_\_.py                           |    0    | 
 projects/admin.py                                  |   53 +  | 
 projects/models.py                                 |  122 +  | 
 projects/urls.py                                   |   18 +  | 
 projects/views.py                                  |  371 ++ | 
 requirements.txt                                   |    1 +  | 
 sample.env                                         |    1 +  | [See Environment Variables](#env)
 sass/main.sass                                     |    0    | [See SASS Notes](#sass)
 sharing/\_\_init\_\_.py                            |    0    | 
 sharing/models.py                                  |   26 +  | 
 sharing/service.py                                 |   72 +  | 
 sharing/urls.py                                    |    8 +  | 
 sharing/views.py                                   |   59 +  | 
 shell/database-setup.sh                            |    4 +- | 
 shell/gcloud-pull-staging-files.sh                 |   25 +- | 
 shell/gcloud_authenticate.sh                       |    4 +- | 
 shell/install-deps.sh                              |    4 +- | 
 static/css/main.css                                |    0    | 
 static/css/main.css.map                            |    0    | 
 static/css/style.css                               | 2143 ++ | [See SASS Notes](#sass)
 static/css/vendor.css                              | 5822 ++ | 
 static/img/histogram.png                           |  Added  | 
 static/img/scatter-plot.png                        |  Added  | 
 static/img/seqpeak.png                             |  Added  | 
 static/img/violin-plot.png                         |  Added  | 
 static/js/base.js                                  |  100 +  | 
 static/js/cohort_details.js                        |   51 +- | 
 static/js/cohort_list.js                           |  391 ++ | 
 static/js/dashboard.js                             |   49 +  | 
 static/js/data_upload.js                           |  639 ++ | 
 static/js/data_upload/upload.js                    |  175 +  | 
 static/js/genericplot.js                           |    1 -  | 
 static/js/genes.js                                 |  227 +  | 
 static/js/helpers/vis_helpers.js                   |  144 +- | 
 static/js/landing.js                               |    4 +- | 
 static/js/libs/require-text.js                     |  391 ++ | 
 static/js/project_details.js                       |   73 +  | 
 static/js/project_list.js                          |   46 +  | 
 static/js/project_request.js                       |   37 +  | 
 static/js/user_landing.js                          |   22 +- | 
 static/js/variables/variables.js                   |  318 ++ | 
 static/js/visualizations/plotFactory.js            |  551 ++ | 
 static/js/workbooks.js                             |  238 +  | 
 static/js/workbooks_list.js                        |   73 +  | 
 static/templates/upload_file_list_item.html        |   18 +  | [See Template Notes](#clientside)
 static/templates/upload_input_table.html           |   47 +  | [See Template Notes](#clientside)
 tasks/views.py                                     |    2 +- | 
 templates/GenespotRE/about.html                    |   13 +  | 
 templates/GenespotRE/css_test.html                 |  321 +- | 
 templates/GenespotRE/dashboard.html                |  233 +  | 
 templates/GenespotRE/sample_analyses.html          |  131 +  | 
 templates/accounts/account/messages/logged_in.txt  |    0    | 
 templates/base.html                                |  150 +- | 
 templates/cohorts/cohort_details.html              |  301 +- | 
 templates/cohorts/cohort_list.html                 |  529 ++ | 
 templates/cohorts/new_cohort.html                  |  173 +- | 
 templates/genes/genes_detail.html                  |   56 +  | 
 templates/genes/genes_edit.html                    |   65 +  | 
 templates/genes/genes_list.html                    |   58 +  | 
 templates/genes/genes_upload.html                  |   83 +  | 
 templates/projects/project_detail.html             |   91 +  | 
 templates/projects/project_list.html               |  153 +  | 
 templates/projects/project_modals.html             |  131 +  | 
 templates/projects/project_request.html            |   45 +  | 
 templates/projects/project_upload.html             |  144 +  | 
 templates/projects/study_modals.html               |   44 +  | 
 templates/share/site_header.html                   |  293 +  | [See Template Notes](#templates)
 templates/sharing/email_existing_user_share.html   |   46 +  | [See Sharing Notes](#sharing)
 templates/sharing/email_existing_user_share.txt    |   12 +  | 
 templates/sharing/email_new_user_share.html        |   49 +  | 
 templates/sharing/email_new_user_share.txt         |   14 +  | 
 templates/sharing/sharing_detail.html              |   51 +  | 
 templates/variables/variable_detail.html           |   75 +  | 
 templates/variables/variable_edit.html             |  280 +  | 
 templates/variables/variable_list.html             |   67 +  | 
 templates/variables/variable_list_modals.html      |   41 +  | 
 templates/visualizations/plot.html                 |   21 +- | 
 templates/workbooks/workbook.html                  |  230 +  | 
 templates/workbooks/workbook_list.html             |   78 +  | 
 templates/workbooks/workbook_modals.html           |   95 +  | 
 templates/workbooks/workbook_plot.html             |  178 +  | 
 templates/workbooks/workbook_samples.html          |    7 +  | 
 templates/workbooks/worksheet_modals.html          |   69 +  | 
 variables/\_\_init\_\_.py                          |    0    | 
 variables/models.py                                |   91 +  | 
 variables/urls.py                                  |   24 +  | 
 variables/views.py                                 |  305 +  | 
 visualizations/data_request.py                     |  160 +  | 
 visualizations/plot_enums.py                       |  149 +  | 
 visualizations/plot_factory.py                     |  128 +  | 
 workbooks/\_\_init\_\_.py                          |    0    | 
 workbooks/admin.py                                 |    3 +  | 
 workbooks/models.py                                |  478 ++ | 
 workbooks/tests.py                                 |    3 +  | 
 workbooks/urls.py                                  |   40 +  | 
 workbooks/views.py                                 |  208 +  | 
 240 files changed, 30342 insertions(+), 513 deletions(-)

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

### Continuous Integration

These are additional variables used by the continuous integration during building and deployment

Name | Description
--- | ---
`GCLOUD_BUCKET` | The Google Cloud bucket where the following files are contained
`STAGING_ENV_FILE` | The file path to the .env file to be used on a staging environment. E.g. `path/to/staging.env`
`STAGING_CERT_FILE` | The file path to the client-cert.pem file
`STAGING_KEY_FILE` | The file path to the client-key.pem file
`STAGING_CA_FILE` | The file path to the server-ca.pem file
`STAGING_SECRETS_FILE` | The file path to the client_secrets.json file
`STAGING_PEM_FILE` | The file path to the privatekey.pem file

<a id="admin"></a>
# Admin Setup

There are a few things that need to be setup now in the admin area. These are administrative actions that do not have non-admin workflows at the moment.

### Google Projects

Google Projects and Google Buckets should be setup for each user. Users will not be able to upload data until they have been associated with a Google Project and a Google Bucket. Then, these values will be used by the system during data upload for storage of their data.

When the user does not have a Google Project, they are shown a request form which is setup to send an email to a particular URL. This email is set with the `REQUEST_PROJECT_EMAIL` environment variable. To post to a Google Groups board, you simply need to place the email that is used to create a new post.

### Public Projects/Studies

Any public projects or studies should be created through the admin interface so that they can be made public for all users to see. This includes TCGA, and it will not show up in the public project list until it is added to the system.

The same can be done for the data tables associated with TCGA. Because they share similar structures to user uploaded data, you can manually add the TCGA tables to the "User Data Tables" area in the admin interface for future use. Though, strictly speaking, this is not necessary.

### Public Workbooks

There is a similar "public" flag on workbooks which can be used to create public/sample workbooks. 

<a id="sass"></a>
# SASS, SCSS and Styling

As part of our UI development work, we wanted to pull in and customize Bootstrap as went went. The current styles in the system were built on SASS while Bootstrap uses SCSS and to maintain both, we used a converter built on [Gulp](http://gulpjs.com/) to convert the shared variables file.

When the styles are compiled, they are put into the `static/css/styles.css` file rather than the `main.css` file. This was mostly to avoid conflicts and because they are compiled from different sources. ** The `templates/base.html` file no longer loads in the `static/css/main.css` file**. Going forward, the two likely need to be merged into one source and destination so that styles can be edited in a single place. This is mostly an artifact of two teams working simultaneously on a pre-compiled destination like this.

The `Gulpfile.js` file in the project root directory is used to convert the `variables.sass` file to SCSS for Bootstrap to import it. *We also enable auto-prefixing for browsers in that file* so that we can write for a single browser without having to worry about what prefixes we need to support.

To run and compile the styles you can
 1. Install [Node.js](https://nodejs.org/)
 2. Run `npm i` in the root project directory
 3. Run `gulp` on the command line

It will watch for changes in the `blink_sass` folder and recompile as necessary. Note that at the moment this is not hooked into vagrant automatically, but can be very simply in the `shell/vagrant-start-server.sh` file.


