# Compilation Instructions
## WARNING
Do not leave any sensitive information in the backe/library/static folder. 
All files in the static folder will be distributed along with the application.

## Windows
### Requirements
 - Python 3.11: [Download](https://www.python.org/downloads/) or ```choco install python```
 - 7z: [Download](https://www.7-zip.org/download.html) or ```choco install 7zip.install```
 - Isso Setup: [Download](https://jrsoftware.org/isdl.php)
 - Node.js: [Download](https://nodejs.org/en/download/current) or ```choco install nodejs``` or ```winget install -e --id OpenJS.NodeJS```

Make sure that all are available on the path
```shell
$ python --version
$ 7z
$ iscc
$ npm --version
```
### Automated Install
Run ```build.ps1```

### Manual Install
1. Frontend
  - ```cd frontend```
  - Check if the ```.env``` variable ```REACT_APP_BACKEND_URL``` is correct
  - Install required packages ```npm install```
  - Build the frontend ```npm run build```
2. Copy the built frontend to the backend

## TODO: FINISH ME



