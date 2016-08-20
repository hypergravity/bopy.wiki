# Steps to set up an account and a new repository
1. Register an account, i.e., hypergravity. Then the page on github would be [https://github.com/hypergravity](https://github.com/hypergravity)
1. Add a new repository, say, bopy. The link is [https://github.com/hypergravity/bopy.git](https://github.com/hypergravity/bopy.git)
1. Generate rsa key: `$ ssh-keygen -t rsa -b 4096 -C "your_email@example.com"`
1. Copy the key, and paste it in the Github account: `$ gedit ~/.ssh/id_rsa.pub`


***

# Useful software: **gitk**
To install **gitk**, type:

    sudo apt-get install gitk

Check whether **gitk** is installed:

    $ which gitk

If installed, it will tell you:

    /usr/bin/gitk


***


# Useful commands - local to remote
There are several commands very useful:

    git init
    git add .
    git commit -m "First commit"
    git remote add origin https://github.com/hypergravity/bopy.git
    git push origin master
    # Pushes the changes in your local repository up to the remote repository
    # you specified as the origin

# Useful commands - remote to local - I prefer this
## general setup
    git config --global user.name "Bo Zhang"
    git config --global user.email "bozhang@nao.cas.cn"
    git config --global push.default matching
    git clone git@github.com:hypergravity/bopy.git
    cd bopy/
    touch README.md
    git add README.md
    git status
    git commit -m "bopy is coming"
    git push origin master

## code history
    git log
    git reset --hard 723a0f617fabcc9f1bb4c350d6e51a5d35fe1029
    git push --force

***

# Useful videos (Chinese)

[http://www.tudou.com/programs/view/7RqMt2ArmUY/](http://www.tudou.com/programs/view/7RqMt2ArmUY/)

[http://www.tudou.com/programs/view/la2AcmOLa6U/](http://www.tudou.com/programs/view/la2AcmOLa6U/)

# Quick setup
[https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/](https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/)