Notes on the current implementation and to do list.

# Introduction

I wrote this lib in my spare time, at home, while working at [Double Negative](http://www.dneg.com/) (DNeg) in London, on ["Hellboy II -- The Golden Army"](http://www.imdb.com/title/tt0411477/). While the lib was never used on that show, the team working on ["The Dark Knight"](http://www.imdb.com/title/tt0468569/), at the same time, were interested in it.
So I cleaned up the source and added a few bits & bobs. The cleanup was mainly making sure another developer could pick up my code -- i.e. adding comments and cleaning up naming.

Unfortunately, I never made a copy of this changed lib, when I left DNeg. After that, DNeg's Philippe Leprince pushed me to release this as FOSS and tried to recover the last version from my backed up home folder at DNeg, but no luck. :)

So basically, here's the list of todos. 

Don't let this list scare you btw. This lib is ready to be used in production, as-is.

# To Do

* Add proper exceptions & exception handling (currently methods just return booleans to indicate success/failure).
* Once [boost::filesystem v3](http://mysite.verizon.net/beman/v3/v3.html) is out, replace some of the custom methods with the new stuff in there, e.g. filecache::read_link() can be replaced with boost::filesystem::read_symlink().
* Find out why some headers are missing on some distros, e.g. Fedora Core was missing linux/nfs_fs.h which defines the NFS super magic id needed to identify NFS mounts as such.
* Add some more comments. :)