Journal allows for the creation of custom themes. It utilizes [Mustache](https://mustache.github.io/) to turn themes into pages. To see an example theme, look at `themes/default/`.
Every theme has its own folder in `themes/` with its name. It is highly adviced to have a basic understanding of the syntax of [Mustache](https://mustache.github.io/) before creating custom themes.

Journal requires the following files and folders to be existent in a themes folder:

### base.html
This files holds a scaffold and will be wrapped around every other page. Journal will also require you to have a '{{{ content }}}' tag in your base.html in which other pages will be inserted. 
Availible variables are:
- content : Code for the page that will be inserted
- title : Title of the page
- description : Blog description
- copyright : Blog copyright text
- language : Language code of the blogs language (for use in html lang tag)
- url : URL of the final blog (e.g. https://example.com)
  
Availible methods are:
- include : Include another .html file
  
Example base.html
```html
<!DOCTYPE html>
<html lang="{{ language }}">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>{{ title }}</title>
</head>
    <body>
        {{# include }}
            parts/nav
        {{/ include }}

        {{{ content }}}

        {{# include }}
            parts/footer
        {{/ include }}
    </body>
</html>
```
### home.html
This file will be used to create your blog homepage. A `post` area should be created. This area will be repeated for every post. This page will be wrapped inside base.html.

Availible variables are:
- post : Array of all posts
- title : Blog title
- description : Blog description
- copyright : Blog copyright text

Inside `post` you can use:
- title : Title of the post. This should always be inserted using triple-brackets as the title has already been escaped
- text : Full post text.This should always be inserted using triple-brackets as the title has already been escaped
- `trimmedText` method : Only get a trimmed text of sepecified length (see example)
- path : Relative path to the post (e.g. my-post.html)
- url : Absolute URL to the psot (e.g. https://example.com/my-post.html)
- id : ID of the post

Example home.html
```html
<h1>Home</h1>

{{# post }}
<h1>{{{ title }}}</h1>
<p>{{# trimmedText}}150{{/ trimmedText}}</p>
<a href="{{ path }}">Open post</a>
<a href="{{ url }}">Absolute URL</a>
{{/ post }}

{{^ post }}
<b>There are no posts yet!</b>
{{/ post }}
```
### post.html
This file will be used to create pages for all posts. This page will be wrapped inside base.html.

Availible variables are:
- title : Title of the post. This should always be inserted using triple-brackets as the title has already been escaped
- text : Full post text.This should always be inserted using triple-brackets as the title has already been escaped
- path : Relative path to the post (e.g. my-post.html)
- url : Absolute URL to the psot (e.g. https://example.com/my-post.html)
- comments : Code for comment section*

You should add a triple-bracketed `comments` to your post.html to add support for a comment section. This will be replaced with the comments section of the chosen comment provider when generating static pages. 

Example post.html
```html
<h1>{{{ title }}}</h1>
<p>{{{ text }}}</p>

{{{ comments }}}
```
### assets/
The assets folder should contain all additional assets that are required for the theme (i.e. css and js files). This folder will be copied to public/assets/ automatically.

Example assets/
```
assets/
    css/
        style.css
        bootstrap.min.css
    js/
        plugins.js
        main.js
        jquery.min.js
        bootstrap.min.js
```

## Theme watcher
When developing themes it can get very annoying to regenerate static blog files on every change in the theme. To help with this work, Journal comes with a theme watcher. The theme watcher will watch for changes in your theme folder and automatically regenerate the static blog files.
Journals theme watcher is build with Node.JS. You will first need to install its dependencies with
```bash
npm install
``` 
You can then start the theme watcher via
```bash
npm run watch [theme name]
```
replacing `[theme name]` with the name of your themes folder.

Theme watcher will now watch your folder and trigger a regeneration when a file changes. It is not required to change Journals theme to the developed theme - it will automatically be used for regeneration of static files when using the theme watcher.