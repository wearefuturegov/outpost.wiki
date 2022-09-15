## Developers guide to getting setup with Outpost

Skip the parts that are not relevant to you.

### Installing nodejs

**NB: Don't install from nodejs.org it messes with nvm**

* Install nodejs `brew install node`
* Install [Node version manager](https://github.com/nvm-sh/nvm)
* [Install yarn](https://yarnpkg.com/getting-started/install) 


A useful app to install is nmongodb-compass. `brew install --cask mongodb-compass`

### Installing ruby

* Install ruby `brew install ruby`
* Install rbenv `brew install rbenv`
* Install postgresql `brew install postgresql`

Use postico to view the database in a gui `brew install --cask postico`

* `rbenv install 3.0.3` NB version may change

If your using oh-my-zsh the [postgres plugin](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/postgres) is very handy.

## Installing Outpost platform

This walks you through setting up Outpost, Outpost API and Scout. You can leave out the parts you don't need.

```sh
mkdir outpost-platform
cd outpost-platform
git clone git@github.com:wearefuturegov/outpost.git
git clone git@github.com:wearefuturegov/outpost-api-service.git
git clone git@github.com:wearefuturegov/scout-x.git
```



### Installing Outpost

## Setup postgres for outpost

Create the outpost user and role

```sh
createuser -s outpost
```

## Setup API keys

```sh
cd outpost
bundle install
npm install
```


## Trouble shooting

### Webpacker can't find application.js

`Webpacker can't find application.js in /Users/han/src/outpost-platform/outpost/public/packs/manifest.json. Possible causes:`
![Screenshot 2022-09-15 at 1 23 54 pm](https://user-images.githubusercontent.com/649148/190402766-387e7284-b516-409f-9117-4b48b83d4b51.png)

