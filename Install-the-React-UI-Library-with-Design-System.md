One of the biggest advantages of React is its great community. The community creates tons of useful open source libraries.

When I start a new React project I want to move fast, and focus only on building project-specific functionality rather than creating boilerplate. I try to use as many existing libraries as possible rather than reinventing the wheel.

And I always prefer to use an existing component library instead of building my own components from scratch – at least for the prototyping phase.

If your company has many products you might consider hiring a designer to create your own design system. Otherwise, you could use an existing one, and customize its theme.

The best libraries allow you to modify the look and feel of their components, such as changing the color palette, icons, fonts, and so on.

In this tutorial, I decided to use a free UI library built by Alibaba called Ant Design. The components are easy to use, and they are flexible, so we can easily fit them into our needs. I also use it for work, so learning it was not a waste of time.

To install Ant Design you can use npm or yarn. I am using npm in this tutorial:

```
$ npm install --save and
```
Now, we can import a new design system in our main style file by replacing the content with the following code:

```
# file: https://github.com/uiuxarghya/8bits/blob/master/styles/globals.css

@import '~antd/dist/antd.css';
```

You might notice that your application has changed its styles and uses another font:

![theme-change.png](https://www.freecodecamp.org/news/content/images/size/w1600/2021/03/theme-change.png)


We need to also install axios. It is a bit more of an advanced HTTP client compared to fetch. It supports error handling and types out of the box. We don't need to implement it on our own, so we can get straight to business.

```
$ npm install --save axios
```