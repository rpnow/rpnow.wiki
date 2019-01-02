## Welcome
Welcome to the RPNow wiki! This is for developers who want to contribute to RPNow, but aren't sure where to start.


## The basics
RPNow is a simple web server written in Node.js. It uses pkg to build a single executable file, and requires no other web server to be installed (No Apache, Nginx, etc). It also writes all of its data to a single file on disk, and does not require a separate database server to be installed (No MySQL, etc)

For more detailed information, see the [technology overview](https://github.com/rpnow/rpnow/wiki/Technology-overview).


## Setting up your dev environment
To develop RPNow, you'll need [Git](https://git-scm.com/downloads) and [Node.js](https://nodejs.org/en/). Install both of these on your computer, if you haven't already.

[Clone the RPNow project.](https://github.com/rpnow/rpnow) Then, open up a command line in the project folder and run `npm install` to install required packages. Now everything is set up and you're ready to start.


## Developing
Try running your development version of RPNow! Run `npm run start-dev`, which will launch the server, and watch for changes you make to the code. When any code is changed, the server will restart, and you will be able to see the changes by simply reloading the page.

If you're not sure what code editor to use, I recommend [VS Code](https://code.visualstudio.com/) with the [Vetur](https://marketplace.visualstudio.com/items?itemName=octref.vetur) plugin for editing `.vue` files.
