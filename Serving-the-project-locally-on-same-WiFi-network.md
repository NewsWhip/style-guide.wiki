Prerequisites:
- Angular CLI globally installed

Steps:
- Run `ng build --prod` in the root of your project
- The built files will end up in the `dist` folder
- Then install http-server, `npm i -g http-server`
- Nav to the dist directory and run `http-server -o`
- Then send on your link with `{{YOUR_IP}}:{{PORT}}` to whoever you're sharing with