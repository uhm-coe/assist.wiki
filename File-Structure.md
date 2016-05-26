### Current File Structure (as of 5/26/2016)
This is a basic file structure for Assist.

    assist/
    |  includes/
    |  layouts/
    |  plugins/
    |  posts/
    |  img/
    |  assets/
    |  |  js/
    |  |  |  bootstrap.min.js
    |  |  |  jquery.min.js
    |  |  |  main.js
    |  |  |  modalizer.js
    |  |  |  results.js
    |  |  |  search.js
    |  |  |  set-query.js
    |  |  scss/
    |  |  |  bootstrap-overrides.scss
    |  |  |  custom-styling.scss
    |  |  |  fonts.scss
    |  |  |  mixins.scss
    |  |  |  post.scss
    |  |  |  variable.scss
    |  assets-dist/
    |  |  js/
    |  |  |  bootstrap.min.js
    |  |  |  jquery.min.js
    |  |  |  all.min.js
    |  |  css/
    |  |  |  bootstrap.min.css
    |  |  |  all.min.css
    |  |  |  print.css
    |  how-to/
    |  strategies/
    |  troubleshooting/
    |  wiki-images/
    |  index.html
    |  search.html
    |  404.html

# Core Folders

Our core folders consist of: __includes/__, __layouts/__, __plugins/__ and __posts/__.

### Includes folder
The includes folder is used to hold small page fragments that you might want to use throughout your site. Ex: footer.html, header.html, sidebar.html, etc.

### Layouts folder
The layouts folder contains our site's layouts (aka templates).

### Plugins folder
The plugins folder contains any custom written plugins written in ruby.

### Posts folder
This folder contains all of our posts. This will be the most used folder. Each post in this folder is a markdown file and should use the file extension ".md" or ".markdown". The naming convention of these files is very important and __MUST__ follow the format: __YEAR-MONTH-DAY-TITLE.md__

An example post would be: __2016-03-16-sample-title-here.md__

# Images folder
The images folder contains all images used in our articles. Each article will have it’s own image folder within this folder. When creating a new post make sure the image folder name and the article itself are the same.

For example, if I were to write an article titled,  __2016-03-16-sample-title-here.md__ the image folder for this article would be named __2016-03-16-sample-title-here__.

Naming each individual image is just done by giving using the word “image” followed by the number of the step within the sequence the image is for.

For example, the first image in the __2016-03-16-sample-title-here.md__ post would be: __image00.png__

You’ll eventually end up with something like this.

[[/images/file-structure/img00.png]]

# Wiki-Images folder
The wiki-images folder contains all the images used in the Wiki. 

# Category Folders
Each category in Assist is a folder containing the category's page. Assist only has 3 categories (__How-to, Strategies, and Troubleshooting__) and therefore only needs 3 folders, each with its own index.html inside.

# Assets Folders

### Assets Folder
The assets folder contains our SOURCE styling and scripts. These are the actual files that a developer will be modifying. These files will be compiled and generate into the distribution assets.

For a more detailed explanation of a Jekyll file structure, you may want to checkout Jekyll’s documentation on the [directory structure](https://jekyllrb.com/docs/structure/).

### Assets-dist Folder
The assets folder contains our styling and scripts. These files are not modified or touched. They are only generated from __assets/__.
