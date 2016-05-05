# Package Entropy Tracker

PET is a collection of scripts that gather information about your (or your group's) packages. It allows you to see in a bird's eye view the health of hundreds of packages, instantly realizing where work is needed.  

Link: http://pet.alioth.debian.org/  

# Backlog

* Flag (ssl cert)  
* Flake8  
* CI (travis/coveralls)  
* Tests  
* Highlight packages with newer versions in the archive than in git (i.e. missing pushes).
* Change /gitweb|cit/ (and adjust paths) in webapp.
* Small bug in "Missing tags" logic; cf. http://pet.debian.net/pkg-perl/pet.cgi and libdancer2-perl
* Write systemd unit for petd.
* Write documentation (and maybe tools) on how to add new teams.
* Show bug reports from Ubuntu 
* Track package status in stable
* RSS feeds (for different categories/parameters; ready-for-upload and RC buggy being the most interesting ones)
* IRC/Mail reminders
* Interface changes
