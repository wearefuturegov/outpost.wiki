For conceptual information please see [Outpost API](Outpost-API).

expressJS API
uses an atlas MongoDB
Google cloud platform


API docs: [https://github.com/wearefuturegov/outpost-api-service/wiki](https://github.com/wearefuturegov/outpost-api-service/wiki)

# Deployment checklist


ENV VAR | Value | Description | Service
-- | -- | -- | --
`DB_URI` | `mongodb+srv://<USERNAME>:<PASSWORD>@<INSTANCE>/<USERNAME>?retryWrites=true&w=majority` | Provided by Atlas MongoDB Atlas | MongoDB
  |   |   |  
`GOOGLE_API_KEY` |   | used for geocoding from location= parameters. Needs the geocoding API enabled. | See [Google maps](#Google maps) |   |   |  


<p>No restrictions |</p>



# MongoDB Atlas

- create a project 
- staging: M0 sandbox will do 
- **Dont forget to name it (hidden at the bottom!!) `project-outpost-env`**

- under `security > database access` - give user role `atlasAdmin`



# Google maps

## What you will need to create

Don’t forget to make the staging and dev ones - never use the wrong ones in the wrong environment.

- `outpost_api_service_geocode_prod`, `outpost_api_service_geocode_dev`, `outpost_api_service_geocode_staging`
    - AKA `GOOGLE_API_KEY`
    - APIs:
        - Geocode API
    - Restrictions:
        - None