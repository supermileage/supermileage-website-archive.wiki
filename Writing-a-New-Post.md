*This may look intimidating, but in reality it's quite simple! Just follow these steps:*

### 1. Get Writing Permissions
First [create a GitHub account](https://github.com/join) if you don't already have one. Then make sure you are a collaborator for this GitHub project. Just ask someone on the admin team to help you with this.

### 2. Create a New Post
Navigate [here](https://github.com/supermileage/supermileage.github.io/tree/master/_posts) and click the `+` sign to create a new file. Make sure you are in the `_posts/` folder!

![plus sign](http://supermileage.github.io/images/readme-new-file.png)

Name your file according to the [Jekyll post naming format](http://jekyllrb.com/docs/posts/#creating-post-files). The basic naming format is `YYYY-MM-DD-title.md`. The title can be multiple words separated by dashes. Use leading zeros in the date when appropriate!

### 3. Add Content to your Post
Always add the following snippet to the top of your post, where title is the title of your post (doesn't necessarily have to match the one in the filename):
```markdown
---
layout: post
title: Some Awesome Title
---
```
Make sure `post` is all lowercase!

Leave an empty line after this and start writing your post! We are using Markdown to format our posts, which might seem a bit intimidating but it's actually very simple. You can check [this reference](https://daringfireball.net/projects/markdown/basics) as a guide, or just [look at some examples](http://www.markitdown.net/markdown). You can test what you've written with the "Preview" button.

### 4. Publish your Post
In the end it should look something like this:

![post example](http://supermileage.github.io/images/readme-file-example.png)

Now just click "Commit new file". That's it!

### Editing a Post (or Page)
If you're editing a page, go to the [main page of the project](https://github.com/supermileage/supermileage.github.io). If you're editing a post, go to the [_posts folder](https://github.com/supermileage/supermileage.github.io/tree/master/_posts).

Click on the file you want to edit. They're usually named pretty logically and should end in `.md` which is a Markdown file. Click pencil :pencil2: at the top and edit away.

### Advanced Stuff
#### Images
The easiest way to add images is to upload them to [imgur](http://imgur.com/). Then copy the **direct link** and format it like this in your post:
```markdown
![image description](http://i.imgur.com/some-direct-link.png)
```
*Notice the sneaky exclamation mark at the start. This differentiates an image from a normal link.*

Make sure to keep a backup of the image somewhere safe, just in case imgur goes down!

Ideally one would upload images to the `images/` folder in the repository, but this is non-trivial if you don't know how to use Git. If you do, please do!