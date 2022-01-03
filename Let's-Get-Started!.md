Let's Get Started!
We need to create a new Next.JS project, and we can do that by typing the following command in the terminal:

```bash
$ npx create-next-app 8bits
```
You can replace the 8bits with your own name. I decided to call my project this.

Now we will configure our project to support TypeScript. Of course, you can use Next.JS without TypeScript but I prefer to use it whenever possible.

TypeScript adds type checking to JavaScript code, and it opened a new world for me. My speed of development increased because I no longer needed to check the types of each variable. I make fewer mistakes and save so much time I'd previously spent on debugging.

The configuration is simple: we need to create a `tsconfig.json` file, install TypeScript, and run the development server:

```bash
$ cd 8bits
$ touch tsconfig.json
$ npm install --save-dev typescript @types/react @types/node
$ npm run dev
```
You should see the notification saying that Next.JS detected TypeScript, and it configured it for us:

```
> 8bits@0.1.0 dev
> next dev

ready - started server on 0.0.0.0:3000, url: http://localhost:3000
We detected TypeScript in your project and created a tsconfig.json file for you.
```
Unfortunately, Next.JS will not convert existing JavaScript files into TypeScript, so we need change them on our own.

No worries, there are only three files. We will need to change the extensions of all React files to `.tsx`, and all other files to `.ts`# :

```bash
$ mv pages/index.js pages/index.tsx
$ mv pages/_app.js pages/_app.tsx
$ mv pages/api/hello.js pages/api/hello.ts
```
That's how our project tree looks after the changes:

<div>

<img width="50%" src="https://www.freecodecamp.org/news/content/images/2021/03/file-name-change.png">

</div>

