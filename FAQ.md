Welcome to the stars-at-night wiki!

** What exactly is the build and release process? **

For convenience, there are 2 repos: GitHub and SVN. The GitHub repo is the only source of truth.
The GitHub repo is for work in progress and for orderly source control management. 
Releases and branches are maintained here. On my laptop, that is in 
/Bitnami/wordpress-4.6.1-5/apps/wordpress/htdocs/wp-content/plugins/stars-at-night
This is to facilitate testing on a local Wordpress web stack. 
Once the code is ready, It can be copied to the SVN repo. SVN is used only because it is the supported WordPress repo. 
Both repos are kept in precise sync via releases. The release numbering in both repos is the same, and follows the 
sequence 1.0, 1.1 etc. Minimal releases may use the format 1.5.1.

Here is how to do perform a release:
1. Prepare your new code on a GitHub dev branch. 
2. Make sure you have edited readme.txt and stars-at-night.php, and put the new release number in the header docs
of both files. 
3. Commit and push to the central GitHub repo, then merge to master. 
4. Copy the files that belong in the Wordpress release to the svn trunk directory. On my  laptop, that is under stars-at-night. Not every file in the git repo should be copied. Only the images, php, css, and readme.txt

