Creating your own version of a lernOS Guide is easy. This tutorial describes the necessary steps.

# Scenario
* You are an employee of the fictional tech company Simenes wants to create a custom version of the lernOS for You Guide
* You want to change a kata so that an internal network is used as example
* You want to change the color of the coverpage to #009999 and add change the logo to a “Simenes loves lernOS” image
* You use a Windows 10 PC on which you are able to install Software

# What You’ll Need
* Github account
* Software: Github Desktop
* A Markdown Editor e.g. Typora
* Other software mentioned in the text below

# Step 1
Log in to github and navigate to https://github.com/cogneon/lernos-for-you. Click on Fork in the upper right to create your own copy of the lernos repository.

Open github desktop, log in, an sync your lernos-for-you repository to you local computer.

# Step 2
The .md file in the repository is the source file for the guide. You can edit it with any text editor. For a comfortable editing process a WYSIWYG markdown editor like Typora is suggested.

After the installation of Typora you can edit the guide. Change the katas or any other content as you like and save it.

# Step 3
The make.bat file in the repository has to be executed to create the target formats of the guide. To make this bat-file work you need to install pandoc, ImageMagick, MiKTeX, Ghostscribt, and Calibre. All software packages must be executable from the Windows command line (Win + cmd). The TeX template used for the lernOS Guides is the [one created by Wandmalfarbe](https://github.com/Wandmalfarbe/pandoc-latex-template).

Install all software packages. Double click on make.bat. If there are any error messages solve all problems. If the script runs successfully there should be the following guide versions in the same directory like the md docx, pdf, html, epub, and mobi.

# Step 4
The metadata for the guide like title, author, date of publication etc. are configured in metadata/metadata.yaml.

Change titlepage-color to “009999”. Put your logo version in the images folder and change logo to the correct filename.

Run make.bat again and your guide should be available as wanted.

# Step 5
Use github desktop to push your changes to the online repository. Your new guide is now publically available.