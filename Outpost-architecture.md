![image](https://user-images.githubusercontent.com/649148/189711964-af56031d-d413-45db-b5a8-e2d39f945015.png)


# Introduction to the Outpost platform architecture

Outpost is currently made up of two *core* applications. 

A typical ‘Outpost’ install consists of [outpost](https://github.com/wearefuturegov/outpost) and the [outpost API](https://github.com/wearefuturegov/outpost-api-service).

Optional applications exist which allow you to display or add to the data kept in outpost, "scouts". 

**Public facing, no authentication**
- [Scout](https://github.com/wearefuturegov/scout-x)
- [Find a childminder](https://github.com/wearefuturegov/find-a-childminder)

**Admin, uses [Outpost oAuth](Outpost-oAuth)**
- [Tell us who you employ](https://github.com/wearefuturegov/tell-us-who-you-employ)


# The Outpost Platform

- [Outpost application](Outpost-application)
- [Outpost API Service](Outpost-API-service)
- [Scout](Scout)
- [Ofsted integration](Ofsted-integration)
- [Reporting](Reporting)


# Outpost

- Ruby on Rails application
- Postgres database
- Uses cron jobs
- Heroku
  - Papertrail
  - Sentry
  - Scheduler
  - Postgres
- GovUK Notify
- Google cloud platform

# Outpost API Service

- expressJS API
- uses an atlas MongoDB 
- Google cloud platform


# Scout

- ReactJS and styled components
- Netlify deploys
- Google cloud platform
- Google analytics
- GovUK Notify

# Ofsted

This is a serverless application that parses the ofsted feed and is consumed by Outpost.

# Metabase

[Metabase](https://www.metabase.com/) is an open source java application used for running reports

