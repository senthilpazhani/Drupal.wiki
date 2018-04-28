Gulp is a tool that helps you out with several tasks when it comes to web development. It's often used to do front end tasks like:

- Spinning up a web server
- Reloading the browser automatically whenever a file is saved
- Using preprocessors like Sass or LESS
- Optimizing assets like CSS, JavaScript, and images

## Why Gulp?
Tools like Gulp are often referred to as "**build tools**" because they are tools for running the tasks for building a website.

The two most popular build tools out there right now are Gulp and [Grunt](https://gruntjs.com). [More on Grunt](https://24ways.org/2013/grunt-is-not-weird-and-hard/). Broccoli focuses on asset compilation, one of the most common build tool tasks. [Brunch](http://brunch.io) is similar in its focus on assets, and it bundles in some of the most common other tasks like a server and file watcher.

ref: 
- https://ponyfoo.com/articles/choose-grunt-gulp-or-npm
- https://www.webpagefx.com/blog/web-design/grunt-vs-gulp/

## What we're setting up?

+ Spins up a web server
+ Compiles Sass to CSS
+ Refreshes the browser automatically whenever you save a file
+ Optimizes all assets (CSS, JS, fonts, and images) for production

You'll also learn how to chain together different tasks into simple commands that are easy to understand and execute.

## Installing Gulp

You need to have `Node.js` (Node) installed onto your computer before you can install Gulp. When you're done with installing Node, you can install Gulp by using the following command in the command line:

     $ sudo npm install gulp -g

The `-g` flag in this command tells npm to install Gulp globally onto your computer, which allows you to use the `gulp` command anywhere on your system.

## Creating a Gulp Project

First, we'll create a folder called `project` to server as our project root as we move through this tutorial. Run the `npm init` command from inside that directory:

      # ... from within our project folder
      $ npm init

The `npm init` command creates a `package.json` file for your project which stores information about the project, like the dependencies used in the project (Gulp is an example of a dependency).

`npm init` will prompt you:





