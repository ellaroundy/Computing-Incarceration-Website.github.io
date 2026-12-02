# Computing-Incarceration-Website.github.io


Ella Roundy and Emily Campos\
Computing and Incarceration\
December 2nd, 2026




This is our README file, a classic document that computer scientists often include alongside their code as a plain text way to summarize their coding work. Notice the short header at the top of our document, this is a classic way to provide key details of your work that someone might otherwise have to search for. Unlike the html files you'll write, nothing fancy is necessary here. Just type directly into the file (if editing on GitHub directly) like you would write an email. 

As you might have noticed if you explored Preston Thorpe's work on our website, he has a really extensive GitHub with many projects. The README files in each repository are the easiest way to get a description of the coding work, so looking out for these is a good first step when you're exploring public code.

Below is an overview of the steps we took to make this website. The first section covers the short but tricky steps of making a live website through GitHub pages, and the second section details how to use html and css to actually display the content you want to on your website. 

- First, set up a GitHub account. We recommend linking it to an email account that you use regularly.
To make a free live site, you can use GitHub Pages (note: the free version requires that this site is public). There are guides online for how to set this up, we used this documentation from GitHub itself: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site. Here is our step-by-step guide, following the GitHub instructions:

- Creating a Repository: A repository is kind of like your project folder. It’ll hold all the documents you need to make your site, and it’s important that they’re in the same place (a lot of coding errors can end up being about files that don’t have access to each other). The owner will probably be the account you just made, unless you want to share this website with a friend and make them an owner (even if the website is shared, the non-owners can still have full editing access! So this step isn’t too important). 
    - Your repository name is your website name, and you can name it whatever you want. Think about the rules that website names usually         have, like avoiding spaces or crazy characters. Make sure that the name ends in .github.io. 

- Deciding a publishing source: Now go back to your GitHub homepage (click on the ‘menu’ bar and ‘home’ if you get lost), and then click on the repository you just created. On the top menu bar, click ‘settings.’ Note that these are the settings for this specific repository, not for your whole GitHub account. Once inside settings, click ‘pages” on the left sidebar. Follow steps 5 and 6 from here: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site. 
    - Something that is not made obvious is how to pick a good branch to deploy your website from. I recommend googling it depending on the     language you’re going to code in. For us, we used html, and from searching online I learned that /docs is a classic name for a deployment     file. So, I went back to my repository, clicked on the main branch, and then clicked ‘add folder’ and titled it ‘docs’ (the slash / is       automatic, so typing it in might confuse GitHub). Then I navigated back to pages and chose /docs as my deployment file. Honestly, this       is the most confusing part!
    - Note: whenever you add something to your repository (like the docs folder) make sure that you commit the change! It’s easy to type         stuff in and think that it’s registered, but make sure to save your work. 

- Creating the Entry File: Now it’s time to create the main file your website will deploy from. For html, a classic name is ‘index.html’ . Make sure that you create this file within the /docs folder! You can always check that files are nested the way you expect by literally clicking through folders and making sure they have the right entries. If something is in the wrong place or you want to rename or reorganize your files, I recommend looking it up. Stackoverflow and Reddit are resources I often use when I encounter errors. 

- Accessing Your Site: Now you have a live (empty) site! To reach it, you can go back to the ‘pages’ tab in the settings sidebar and click the ‘visit site’ link. As long as the website name is the same, you can share that link or keep it open in a browser tab, and it’ll always work.
    - Note: GitHub notes that it can sometimes take up to 10 minutes for the changes you make to your site to actually show up when you         check it online. In my experience, I often need to wait at least 30 seconds to 2 minutes for smaller changes, like a couple paragraphs of     writing. 

Starting the actual HTML code.

I have worked with HTML and CSS before, but not within the past few years. A lot of the time before writing the code was spent refreshing myself on HTML. I used a few different websites that helped me remember the different HTML commands and what code I needed to complete the website. 
The websites I used to help with the HTML code were:

- https://www.w3schools.com/html/html_paragraphs.asp 
- https://www.codecademy.com/article/glossary-html#heading-body 
- https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/footer
  
Some of the websites I used to help me understand and work with the CSS portion of the website were:

- https://www.w3schools.com/cssref/index.php 
- https://developer.mozilla.org/en-US/docs/Web/CSS/Reference

Once I was confident enough to start the code, Ella and I sat down and talked about how we wanted to layout the website. This seemed like the hardest part, we were not sure how to layout all the material and present what we wanted to. This is an important part because once you start coding the website, it is difficult, for me at least, to go back and change the structure of the original code. I wanted to have a basic idea of how everything was going to be laid out before I started coding. 

We originally considered having several different pages for authors, resources, and our person writing, but we eventually decided to simplify the website into three main pages:

- Index.html: which is our homepage
- Authors.html: which is their information page about both authors, their resources, quotes, our person writing and our conclusions
- Bibliography.html: which includes our citations, external links, and image citations.

Once we completed the HTML files, we wanted to make the website more visually appealing. At this point, the HTML contained the entire structure, all of the content about the authors and ourselves, but it still needed color, spacing, fonts and other visual elements. 
I uploaded my HTML files that contained the code, and I asked ChatGPT to create a CSS code file to add visual details to our website. With the files that I uploaded my specific prompt was:
“I am making a website, using these files I upload of my HTML code, help me create a CSS code file that adds visual features to my website.” 
Using the file that AI gave me, I created a new CSS file within my doc and copied the code given to me by AI. The code was very dense, but I looked through it and made any final changes and corrections I deemed necessary. I wanted to use one CSS file for the entire website instead of styling each HTML page individually, which is why I chose to do the main HTML code pages first. I connected the style.css file to each of the HTML pages using this line of code: <link rel=”stylesheet” href=”style.css”> which allowed our original code to be connected to the CSS code AI had given to us in order to add visual pieces to the website. 

