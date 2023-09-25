# Compilation Instructions
## WARNING
Do not leave any sensitive information in the backend/library/static folder. 
All files in the static folder will be distributed along with the application.


## Requirements
### Ubuntu (Tested on WSL 22.04.02 LTS)
 - Python 3.10.6: [Download](https://www.python.org/downloads/)
 - Node.js: [Download](https://nodejs.org/en/download/current)
### Windows
 - Python 3.11: [Download](https://www.python.org/downloads/) or ```choco install python```
 - Node.js: [Download](https://nodejs.org/en/download/current) or ```choco install nodejs``` or ```winget install -e --id OpenJS.NodeJS```
 - 7z: [Download](https://www.7-zip.org/download.html) or ```choco install 7zip.install```
 - Isso Setup: [Download](https://jrsoftware.org/isdl.php)

Make sure that all are available on the path
```shell
$ python --version
$ 7z
$ iscc
$ npm --version
```
### Automated Install
(Windows) Run ```build.ps1```
(Linux) Run ```build.sh```

### Manual Steps
1. Build Frontend
   - ```cd frontend```
   - Set the ```.env``` variables
   - Install required packages ```npm install```
   - Build the frontend ```npm run build```
2. Copy the built frontend to the backend
   - Move files from ```frontend\build``` to the backend folders
      - Folders (css, js) inside ```frontend\build\static\``` should be moved to ```backend\library\static\```
      - Favicon.ico and robots.txt should also be moved to ```backend\library\static\```
      - ```index.html``` should be moved to ```backend\templates\static\```
3. Create, activate a venv and install dependencies (optional)
   - Windows
      ```shell
      python -m venv venv
      .\venv\Scripts\activate
      pip install --no-deps -r requirements.txt
      ```
   - Linux
      ```shell
      python -m venv venv
      source venv/bin/activate
      pip install -r ubuntu_requirements.txt
      ```
4. Run pyinstaller
    - Local App: (Run in ```\backend\```)
      ```shell
      pyinstaller .\pywebview_portable.py --add-data "library;library" --noconfirm --clean --name $applicationName --windowed --icon "library\static\favicon.ico"
      ```
    - Web App: (Run in ```\frontend\```)
      ```shell
      pyinstaller .\pywebview_webapp.py --add-data "build;build" --noconfirm  --clean --name $applicationName --windowed --icon "public\favicon.ico"
      ```
5. Build setup executable (Windows only)(Optional)
     ```shell
     iscc package.iss
     ```



