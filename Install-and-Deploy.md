## Requirements
- nodejs

### Installing Node
If using Ubuntu or WSL2 you can install node via: [Nodesource](https://deb.nodesource.com/)

## Setup
Execute the following in the /printlink3d directory to setup your environment:
```
npm install
```

## Running
Execute the following in the /printlink3d directory to start the local dev server:
```
npm start
```
## Deploy
To deploy changes to live site (Github Pages: [https://j-raymer/printlink3d](https://j-raymer.github.io/printlink3d)):

- Checkout target branch (main)
- Update REACT_APP_GOOGLE_KEY with production key
- Make sure the package.json has the following entries:
  ```
  "homepage": "https://jraymer.github.io/printlink3d",
  ...
  "scripts": {
    "predeploy": "npm run build",
    "deploy": "gh-pages -d build",
  ...
  ```
- Build and deploy by running the following command 
```
npm run deploy
```
- If any issues with deploy check to make sure the gh-pages dependancy is installed:
  ```
  npm i
  ```
  or if gh-pages not included in package.json
  ```
  npm i gh-pages
  ```
  If the production environment variable is not getting pushed, try runing:
  ```
  npm start
  ```
  check updated env variable locally then deploy again.