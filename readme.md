day1 : 

just create the node.js project using : npm init -y


then create a folder as bin and inside that file name it as index.js
in the index.js i just write  "#!/usr/bin/env node".


where #! is called shebang.  which made the script executable. and then we can run this script from command line.

now in package.json add "bin": "./bin/index.js"
for ex: 
{
  "name": "kickstart-react",
  "version": "1.0.0",
  "description": "CLI to quickly setup React + Vite with extras",
  "main": "index.js",
  "bin": {
    "kickstart-react": "./bin/index.js"
  },
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": ["react", "vite", "cli", "setup"],
  "author": "Dhruv Adroja",
  "license": "MIT"
}


where "bin": { "kickstart-react": "./bin/index.js" } tells npm that whenever someone type kickstart-react in terminal, it should run bin/index.js. 


there is command npm link , which will link your local module to global modules.
so now you can use kickstart-react anywhere in your system.