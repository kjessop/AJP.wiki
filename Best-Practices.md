Welcome to the AJP wiki!

I figured I would take some time here to talk about Best Practices when coding. I will attempt to give a real reason for each point mentioned here so as to give real application to why we do things.

#Directory Structure
Folder structure is meant to give a predictable structure to your project. By placing your files in a predictable way you enable yourself and others to understand your workflow and logic for each file. In the absence of a framework (such as our situation here) there is an established, common structure that will help give a readable flow to your project.

#### Directory root >> 
- images/  
  - sub-folders for images ("portfolio" in this case) >>
  - img1.png
  - img2.png
- styles/
  - main.css
  - other_styles.css
- scripts/
  - filename.js
-  index.html

This structure is tried and true. Why this way? 

1. "images/" is non-descriptive, but keeps all the photos, commercial or otherwise, out of your code AND keeps it centralized. Beyond here you just make whatever sub-directories you need in order to stay organized.

2. "styles/" is an important name. You may use .css, .sass, .scss or other files. Styles is just ambiguous enough to work.
3. "scripts/" like "styles/" you have other scripts besides JavaScript, JS is just the default.

4. index.html is the default page lookup in any directory for Apache. You don't _have_ to use it this way, but it makes everybody's life much easier.

#Indentation

Standard indentation is either 2 or 4 spaces. 4 is most common and I prefer it. Always use spaces and have your IDE translate tabs to spaces because other parsers will not look the same and make it hell to read. 

#Naming conventions

## CSS
Best practice is to use dashes. ex: `<p id="hello-my-baby"></p>`. 
## Files
Whatever you choose (typically camelCase or under_score) just stick to it. Don't flip back and forth.

## Classes/Objectives
Again, whatever you choose, stick with it. I like underscore here. It's just preference.