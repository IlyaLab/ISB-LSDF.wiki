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


