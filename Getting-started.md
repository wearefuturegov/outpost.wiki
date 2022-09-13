Developers guide to getting setup with Outpost

* **NB: Don't install from nodejs.org it messes with nvm**
* Install nodejs `brew install node`
* Install [Node version manager](https://github.com/nvm-sh/nvm)
* [Install yarn](https://yarnpkg.com/getting-started/install) 
* Useful app: `brew install --cask mongodb-compass`

* Install ruby `brew install ruby`
* Install rbenv `brew install rbenv`
* Install postgresql `brew install postgresql`
* `brew install --cask postico`
* `rbenv install 3.0.3` NB version may change

If your using oh-my-zsh the [postgres plugin](https://github.com/ohmyzsh/ohmyzsh/tree/master/plugins/postgres) is very handy.



```sh
mkdir outpost-platform
cd outpost-platform
git clone git@github.com:wearefuturegov/outpost.git
git clone git@github.com:wearefuturegov/outpost-api-service.git
git clone git@github.com:wearefuturegov/scout-x.git
```

