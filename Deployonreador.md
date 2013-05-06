Here is a doc about how I installed the production servers for reador service

# The Client server: **zone-project1**
## Virtuoso (semantic database): following http://ods.openlinksw.com/wiki/main/Main/VOSUbuntuNotes
` sudo apt-get update`

`  sudo aptitude install  virtuoso-opensource` => set secret password for virtuoso (error message saying that he choose the default pass => need to be change manually)

`  sudo apt-get install links`

## Rails: following http://doc.ubuntu-fr.org/rubyonrails
` sudo apt-get install curl git-core build-essential zlib1g-dev libssl-dev libreadline6-dev gem libyaml-dev`
