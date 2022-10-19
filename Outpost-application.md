- Ruby on Rails application
- Postgres database
- Uses cron jobs


Heroku
- Papertrail
- Sentry
- Scheduler
- Postgres

GovUK Notify

Google cloud platform

# Deployment checklist

Before deploying Outpost the following information/services will be needed.

Feel free to copy this table and add your details prior to deployment

Some I haven’t included as they are set by Heroku or the resources automatically. I’ve left `DATABASE_URL` in though since its kind of important even though heroku sets it up for you!

## Outpost


| ENV VAR | Value | Description | Service |
| --- | --- | --- | --- |
| `FEEDBACK_FORM_URL` |  | Link to a feedback form for the service. Shown with the BETA banner for community users. | Any |
|  |  |  |  |
| `GOOGLE_API_KEY` | `outpost_geocode_<ENV>` | with the geocoding API enabled, to geocode postcodes | See [Google maps](Outpost-application#Google-maps) |
| `GOOGLE_CLIENT_KEY` | `outpost_maps_<ENV>` | with the javascript and static maps APIs enabled, to add map views to admin screens | See [Google maps](Outpost-application#Google-maps) |
|  |  |  |  |
| `GCP_PROJECT` |  | Used for settings and logo upload | Google cloud storage |
| `GCP_BUCKET` |  | Used for settings and logo upload | Google cloud storage |
| `GCP_PROJECT_ID` |  | Used for settings and logo upload | Google cloud storage |
| `GCP_PRIVATE_KEY_ID` |  | Used for settings and logo upload | Google cloud storage |
| `GCP_PRIVATE_KEY` |  | Used for settings and logo upload | Google cloud storage |
| `GCP_CLIENT_EMAIL` |  | Used for settings and logo upload | Google cloud storage |
| `GCP_CLIENT_ID` |  | Used for settings and logo upload | Google cloud storage |
| `GCP_CLIENT_X509_CERT_URL` | "https://www.googleapis.com/robot/v1/" | Used for settings and logo upload | Google cloud storage |
|  |  |  |  |
| `MAILER_FROM` | `no-reply@blah.com` | From email for emails | GOV.UK Notify / Sendgrid |
| `MAILER_HOST` | `https://outpost.blah.com` | where the app lives on the web, to correctly form urls in emails | GOV.UK Notify / Sendgrid |
| `NOTIFY_API_KEY` |  | API key for GOV.UK Notify | GOV.UK Notify  |
| `NOTIFY_TEMPLATE_ID` |  | Template ID for GOV.UK Notify | GOV.UK Notify  |
| `SENDGRID_API_KEY` |  | Not used | Sendgrid |
|  |  |  |  |
| `OFSTED_API_KEY` |  | API key for ofsted |  |
| `OFSTED_FEED_API_ENDPOINT` |  | Endpoint for ofsted feed |  |
|  |  |  |  |
| `DATABASE_URL` | `postgres://...`  | Filled in automatically by heroku | Heroku |
| `DB_URI` | `mongodb+srv://<USERNAME>:<PASSWORD>@<INSTANCE>/<USERNAME>?retryWrites=true&w=majority` | Provided by Atlas MongoDB | Atlas MongoDB |
| `LANG` | `en_US.UTF-8` |  |  |
|  |  |  |  |
| ~~`SCOUT_BUILD_HOOK`~~ (deprecated) |  | Outpost will make a POST request to this webhook URL whenever taxonomies are changed. Intended to trigger Scout rebuilds. | Netlify |
| ~~`SCOUT_URL`~~ (deprecated) |  | Used in emails when changes have been approved.  | Netlify |
|  |  |  |  |
| ~~`OUTPOST_INSTANCE_NAME`~~  (deprecated) |  | the name of the Outpost instance. This will appear in invite emails to new users, to let them know who the email is from. |  |
| ~~`INSTANCE`~~  (deprecated?) |  | Was used to set instance specific options before settings were introduced |  |


### Extras

- `HEROKU_APP_ID`
- `HEROKU_APP_NAME`
- `HEROKU_RELEASE_CREATED_AT`
- `HEROKU_RELEASE_VERSION`
- `HEROKU_SLUG_COMMIT`
- `HEROKU_SLUG_DESCRIPTION`
- `PAPERTRAIL_API_TOKEN`
- `RACK_ENV`
- `RAILS_ENV`
- `RAILS_LOG_TO_STDOUT` enabled
- `RAILS_SERVE_STATIC_FILES` enabled
- `SECRET_KEY_BASE`
- `SENTRY_DSN`


### More info

`FEEDBACK_FORM_URL`
![image](https://user-images.githubusercontent.com/649148/189724161-db9ac2b6-41d5-4290-bb2a-21562d90a003.png)

# Deploying

## Staging

**NB your heroku remote branch name may vary!**

```sh
git push heroku-outpost-staging production:master
```

Pushes the `production` branch to the heroku staging branch `master`

## Production

**NB your heroku remote branch name may vary!**

```sh
git push heroku-outpost-production production:master
```

Pushes the `production` branch to the heroku production branch `master`

# Cron jobs

- [ ] Add crons needed here


# Google cloud storage

## What you will need to create

**dev, staging and prod!**

1. Google cloud storage > create a bucket
- `outpost_dev`
    - location type: region - `europe-west2` (london)
    - storage classe: `standard`
    - access to objects - "Enforce public access prevention on this bucket" unchecked, access control is uniform
    - protect object data: none    
2. Create credentials in APIs and services > + create credentials > service account
- `outpost-dev`
    - description: `Service account for access to activestorage bucket on development account`
- Grant this service account access to the project
    - skip
- Grant users access to this service account
    - skip
3. Download credentials
- Go into IAM and admin > Service Accounts and find the one you just created, select `keys` at the top
- Click Add Key > key type JSON
- Store the details in 1password `TPX outpost google storage credentials - DEV`
- Add them to the project
4. add service account to bucket
- go to your bucket
- permissions > + add enter email address of service account
- Grant service account access to the project:
    - Cloud Storage > Storage Admin role


How to get cloud storage credentials
```yml
GCP_PROJECT=
GCP_BUCKET=
GCP_PROJECT_ID=
GCP_PRIVATE_KEY_ID=
GCP_PRIVATE_KEY=""
GCP_CLIENT_EMAIL=
GCP_CLIENT_ID=
GCP_CLIENT_X509_CERT_URL=""
```


# Google maps

## What you will need to create

Don’t forget to make the staging and dev ones - never use the wrong ones in the wrong environment.


- `outpost_geocode_prod`, `outpost_geocode_dev`, `outpost_geocode_staging` 
    - AKA `GOOGLE_API_KEY`
    - APIs:
        - Geocode API
    - Restrictions:
        - None
- `outpost_maps_prod`, `outpost_maps_dev`, `outpost_maps_staging`,  (you may already have these created)
    - AKA `GOOGLE_CLIENT_KEY`
    - APIs:
        - Maps JavaScript API
        - Maps Static API
        - Places API
    - Restrictions:
        - Outpost url
