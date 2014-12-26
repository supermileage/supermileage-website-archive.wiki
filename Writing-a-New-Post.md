*This may look intimidating, but in reality it's quite simple! Just follow these steps:*

### 1. Get Writing Permissions
Make sure you are a collaborator for the GitHub project. Just ask someone on the admin team to help you with this.

### 2. Create a New Post
Navigate [here](https://github.com/supermileage/supermileage.github.io/tree/master/_posts) and click the `+` sign to create a new file.

![plus sign](http://supermileage.github.io/images/readme-new-file.png)

Name your file according to the [Jekyll post naming format](http://jekyllrb.com/docs/posts/#creating-post-files). The basic naming format is `YEAR-MONTH-DAY-title.md`. The title can be multiple words separated by dashes. Use leading zeros in the date when appropriate!

### 3. Add Content to your Post
Always add the following snippet to the top of your post, where title is the title of your post (doesn't necessarily have to match the one in the filename):
```markdown
---
layout: post
title: Some Awesome Title
---
```

Leave an empty line after this and start writing your post! We are using Markdown to format our posts, which might seem a bit intimidating but it's actually very simple. You can check [this reference](https://daringfireball.net/projects/markdown/basics) as a guide, but it's probably easier to just [look at the other posts](https://github.com/supermileage/supermileage.github.io/tree/master/_posts) to get a feel for how they work.

### 4. Publish your Post
In the end it should look something like this:

![post example](http://supermileage.github.io/images/readme-file-example.png)

Now just click "Commit new file". That's it!

### Advanced Stuff
You can upload images to the `images/` folder and reference them in your post like so: `![image hover text](/images/image-name.jpg)`. The ideal image width is 1300 pixels.

If you're unfamiliar with Git, it may be difficult to know how to add images. We're trying to find a easy way to solve this problem.