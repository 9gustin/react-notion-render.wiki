## About code blocks

The structure of rendered notion code blocks are: 
```
<pre>
  <code class="rnr-code language-LANG">
    {{YOUR_CODE}}
  </code>
</pre>
```
Where the LANG comes directly from notion API, check the returned langs [here](https://developers.notion.com/reference/block#code-blocks), In this example we're using prism.js, that have their own lang classes, so it's possible that some cases doesnt match, so i invite you to check [prism.js lang classes](https://prismjs.com/#supported-languages).

## Let's colorize it

In v3.7 i added the support for code blocks but this code blocks are rendered white and black. I think to add in this package directly the colorization, but i prefer to let it simple and any user can choose what library use for this, or maybe some people not want use code blocks and this suppose a unnecessary extra size for the package.

Well... let's go, i'm going to use [Prism.js](https://prismjs.com/index.html) for this. This library has a lot of languages supported and various code themes.

1. Go to [prismjs.com/download](https://prismjs.com/download.html), here you have to download the script and the stylesheet. You can choose what languages are you supporting (in my case i choose js, css, html, ts and scss) and what theme you want for the code (in my case i choose TOMORROW NIGHT).
2. Download the css and js and add it to your project as assets.
3. The css must be imported as global styles, like `import "../assets/prism.css";`
4. To use the prism script you have to import it where you going to render the content, like this `import prism from "../assets/prism";` and then you have to execute `prism.highlightAll();` when the content was rendered, in this case must be in a `useEffect`.
```
  React.useEffect(() => {
    prism.highlightAll();
  }, [])
```

And it's all ;) Checkout an example here: [https://blog-template.9gustin.com/5928cc54-15d7-436d-ac70-589d4890d56e](https://blog-template.9gustin.com/5928cc54-15d7-436d-ac70-589d4890d56e)
The repo of this page: [9gustin/notion-blog-nextjs](https://github.com/9gustin/notion-blog-nextjs)

Hope that help you, bye 💖 
