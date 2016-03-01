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



