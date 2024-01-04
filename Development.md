## Setup

- Install NVM: `brew install nvm`
- Check out the repository
- `cd` repo
- `nvm install` (`nvm use` subsequent times)
- `npm install`
- `cd migration`
- `touch .env`
- Now edit `.env` and populate it with the environment secrets provided by another team member

## Execution

- `cd <repo>/migration/src`
- `node import-drupal.js` will execute the scripts