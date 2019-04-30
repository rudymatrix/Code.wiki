	Node.js

https://github.com/nodejs

Download , then add to USER PATH.

Check command:

npm –v

node -v

npm should be add to USER PATH:   

Example PATH:  C:\HTML5\node-v11.0.0-win-x64

How to add PATH:

For Windows 7 these steps worked for me:

1.	Open the Control Panel (Click the Start button, then click Control Panel)

2.	Click User Accounts

3.	Click Change my environment variables

4.	Select PATH and click the Edit... button

5.	At the end of the Variable value, add ;C:\Program Files\nodejs

6.	Click Ok on the "Edit User Variable" window, then click Ok on the "Environment Variables" window

7.	Start a command prompt window (Start button, then type cmd into the search and hit enter)

8.	At the prompt (C:\>) type npm and hit enter; you should now see some help text (Usage: npm <command> etc.) rather than "npm is not recognized..."

Now you can start using npm!

	webpack

https://github.com/webpack/

Download  and setup.

webpack should be add to USER PATH:   

Example PATH:  C:\HTML5\webpack-master\node_modules\.bin

Check command:

npm info webpack

	webpack CLI

https://github.com/webpack/webpack-cli

Check command:

npm info webpack-cli

Q: 

One CLI for webpack must be installed. These are recommended choices, delivered as separate packages:

 - webpack-cli (https://github.com/webpack/webpack-cli)

   The original webpack full-featured CLI.

We will use "npm" to install the CLI via "npm install -D".

Do you want to install 'webpack-cli' (yes/no): n

You need to install 'webpack-cli' to use webpack via CLI.

You can also install the CLI manually.


Step into you project folder, find node_modules\.bin, run command :

C:\webpack-react-tutorial\node_modules\.bin

A: https://stackoverflow.com/questions/48991706/after-installing-webpack-and-webpack-cli-still-getting-error-when-running-webpac

https://segmentfault.com/a/1190000013699050

	React

https://github.com/facebook/react

Demo:

www.ruanyifeng.com/blog/2015/03/react.html

https://github.com/ruanyf/react-demos

	Build and run your app:

npm run build

npm start

	Error fix:

Install command:

npm install –D ****

例如： npm install -D babel-loader @babel/core @babel/preset-env

npm 安装包报错 rollbackFailedOptional

设置：

npm config set proxy http://proxy.***.com:80

npm config set https-proxy http://proxy.***.com:80

--------------------参考链接

https://zhaoda.net/webpack-handbook/install.html

https://www.valentinog.com/blog/react-webpack-babel/#How_to_set_up_React_Webpack_and_Babel_what_you_will_learn

https://webcache.googleusercontent.com/search?q=cache:q-nyMaFAnQ8J:https://imweb.io/topic/5be0159bb5bbd42b053d0458+&cd=8&hl=en&ct=clnk&gl=hk
