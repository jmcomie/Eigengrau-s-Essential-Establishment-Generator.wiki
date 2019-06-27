## Installation:
1. Clone the repository from GitHub
2. Go into the directory and run ```$ npm install``` or ```$ yarn install``` to install all the dependencies required by the project
3. Run ```$ npm run install-compiler``` to download Tweego and the necessary files for it to work
   1. Go inside the .twine folder
   2. Run ```$ chmod +x tweego``` to enable the proper permission for tweego
4. Run ```$ npm start``` to watch for file changes or ```$ npm run build``` to build the files once 
- The entire thing will output to the ```/gh-pages folder``` as the ```index.html``` file if you use the ```npm run build``` command.
- with ```npm start``` you can just reload the page after saving changes to the project.

## Troubleshooting
* If you get something like ![this](https://user-images.githubusercontent.com/31864637/60212460-b04d7400-9837-11e9-91c3-732a30bfcfe0.png), don't worry; there are a couple rogue bugs that are still plaguing the unstable build. Hit 'Restart' or refresh the browser, and it'll eventually roll up a town that doesn't run into that bug.