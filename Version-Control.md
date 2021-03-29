## Importing to new device
Make sure you have this alias in your bashrc or zshrc.:
* alias config='/usr/bin/git --git-dir=$HOME/.cfg/dotfiles/ --work-tree=$HOME'

Then run the script called DotfileInstall in this repository

## Usage
* config status - to check repository status
* config add file - to add a file to the repository
* config add -u - to stage all modifications and deletions without newfiles
* config commit -m "added a file" - to commit a change
* config push - to push to remote repository