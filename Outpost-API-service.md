For conceptual information please see [Outpost API](Outpost-API).

expressJS API
uses an atlas MongoDB
Google cloud platform



# MongoDB Atlas

- create a project 
- staging: M0 sandbox will do 
- **Dont forget to name it (hidden at the bottom!!) `project-outpost-env`**

- under `security > database access` - give user role `atlasAdmin`


# Google cloud storage

## What you will need to create

**dev, staging and prod!**

1. Google cloud storage > create a bucket
- `outpost_dev`
    - location type: region - `europe-west2` (london)
    - storage classe: `standard`
    - access to objects - leave public, access control is uniform
    - protect object data: none    
2. Create credentials in APIs and services > + create credentials > service account
- `outpost-dev`
    - description: `Service account for access to activestorage bucket on development account`
- Grant users access to this service account
    - skip
3. Download credentials
- Go into IAM and admin > Service Accounts and find the one you just created, select `keys` at the top
- Click Add Key > key type JSON
- Store the details in 1password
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
- `outpost_maps_prod`, `outpost_maps_dev`, `outpost_maps_staging`,
    - AKA `GOOGLE_CLIENT_KEY`
    - APIs:
        - Maps JavaScript API
        - Maps Static API
        - Places API
    - Restrictions:
        - Outpost url