# Posts
Now that we know what [Markdown](Markdown "Markdown Wiki Page") and [Front-matter](Front-Matter "Front Matter Wiki Page") are, we can begin to look at how posts are written in Assist.

First, let's get an overview of what a post's layout looks like.

[[/images/posts/img00.png]]

__Orange Container - Front Matter__

Where our [Front Matter](Front-Matter "Front Matter Wiki Page") variables will be declared.

__Blue Container - Markdown__

Where our [Markdown](Markdown "Markdown Wiki Page") content for the article will be written. 

Writing an article in Assist is simple but it still does require a few small details to keep in mind.

# Writing How-to Posts
How-to articles follow a sequential format. They are a series of steps each with its own explanation and image.

[[/images/posts/img01.png]]

## Prepare Images
Before writing our article, let’s prep our images.

For each article in Assist there is a folder that contains images for that article. This folder is located inside of the `img/` directory within the Assist [File Structure](File-Structure "File Structure Wiki Page") and will need to be created by you if you are creating a new post.

__NOTE: The name given to each folder containing images will always match the title of the article that those images are for.__

## Writing the Post
There are 2 options when creating a new post: Option 1, where you create it from scratch, and Option 2, where you copy and paste an already made post and modify it.

### Option 1
First write out your front-matter. If you don’t remember what each variable is or what to assign to each variable, you can go ahead and check out the [Front Matter](Front-Matter "Front Matter Wiki Page") tutorial.

After that we start our markdown [list](Markdown#lists "View links in markdown"). Each list item in our article contains a description for a step followed by an [image](Markdown#images "View images in markdown") showing the step. To help visualize this we can look at the following image:

[[ /images/posts/img02.png ]]

Looks complicated at first, but each how-to article contains this structure. So if you get it down once, you’ll be good to go.

First we define a declare a list item in markdown when we type a number followed by a period. After that we add our descriptive step text followed by a carriage return. You can see in the image above that there is a carriage return symbol. Enabling these invisible characters is explained in the tip below.

Then we add in another carriage return, 4 spaces __(in green rectangle)__, and add our image __(orange rectangle)__.

If you need a refresher for how to create images in markdown, go ahead and follow the explanation [here](Markdown#images "Images in markdown"). 

__NOTE: The text, “`{{ site.pathname }}`” is a liquid variable. This tells Jekyll to use the site’s pathname which will always be rendered to: `https://assist.coe.hawaii.edu/` . What follows is the path to the image itself.__

___Tip: To help out with editing or writing posts, you may want to check a couple options in your text-editor.___

In __Atom__:
Head to `Preferences` and check "Show Indent Guide" and "Show Invisibles".

[[ /images/posts/img03.png ]]

__Show Indent Guide__ will show you indention indicators which will help you out in the long run.
__Show Invisibles__ will show your invisible characters such as carriage returns, spaces, etc.


In __Sublime Text__:
Head to `Preferences > Settings - Default.
Within the file set `draw_white_space` to `all` and `draw_indent_guides` to `true`.

[[ /images/posts/img04.png ]]

### Option 2
This option is simple. Copy an already made post, create a new file, paste the content and modify it. 

___Tip: It wouldn’t hurt to try Option 1 at least once so that you understand what it is exactly you are modifying when doing Option 2.___

__NOTE: Make sure you modify whatever needs to be changed, this could be replacing text or images. Also, don’t forget that you will still need to create a folder containing images for this post.__