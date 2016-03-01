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