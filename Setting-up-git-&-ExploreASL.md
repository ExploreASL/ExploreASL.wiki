# 🚧 Setting up Git

## Obtain a Git-repository copy of ExploreASL ☁️ 

This is called _cloning_ a repository in Git jargon (take some time to familiarize yourself with this jargon, it may seem daunting in the beginning but you will have a steep learning curve).
Run the following in a subfolder of your choice (the cloning procedure will add a new `./ExploreASL` folder):

`git clone https://github.com/ExploreASL/ExploreASL.git`


## Tell CLI your Git credentials 🔑 

First, make sure you have Git credentials, by e.g. signing up with Github.
To tell the command-line interface (CLI) your Git credentials, simply run the following:

`git config --global user.name ‘Henk Mutsaerts’`

`git config --global user.email ‘henkjanmutsaerts@gmail.com’`

(where you replace my details with yours). Note that you can omit `--global` if you want these changes to take effect only for a single repository. This will add the details to `~/.gitconfig`, which will be read after you restart your terminal.


## Personal Access Token for 2FA ⚠️ 
For online access to www.github.com (and ExploreASL), it is best to use 2 factor authentication (2FA) for security reasons.
When you set this up, you cannot push from your terminal to remote/origin anymore with a password only, and you need to set up a Personal Access Token instead. Follow these steps:

1. Make sure you have set up 2FA in github, go to Settings -> Passwords and Authentication -> Set Up 2FA.
2. Create a personal token on www.github.com as explained [in this tutorial](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token). Keep the created token in your screen, as you need to copy it in the next step (it will only be shown once for security reasons).
3. Tell your command-line git to use a token, by following [this manual](https://gist.github.com/ateucher/4634038875263d10fb4817e5ad3d332f).
For Linux you can skip this manual and use the following command, which will tell GitHub that the next time by e.g. `git push` to ask for your token key, which will then be stored automatically:

`git config --global credential.helper store` (note again that you can omit `--global` if you want this for a single repository only).

Now try a `git push` and copy paste your token key when you are asked for the password. This will then be stored and the next time you push you do not need to type this again.