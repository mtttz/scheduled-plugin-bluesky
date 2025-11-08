# Bluesky Timeline 

[![Import](https://cdn.infobeamer.com/s/img/import.png)](https://info-beamer.com/use?url=https://github.com/mtttz/scheduled-plugin-bluesky)

* Shows posts from a tag timeline
* Bluesky instance to pull from and the tag are both configurable
* API key (app password) is needed for some instances like bsky.social

# Adding this package to your existing setups

First of all you have to install this package. The easiest
way is probably to visit the package gallery, select the
package and click on __Import package__ in the top
right corner. 

## API key
For some instances you have to create a Bluesky app password on the instance you want to poll.

# Note to Bluesky instance admins
This package uses the user agent `info-beamer bluesky poller serial` together with a unique serial number per device, so that you can block these requests if they have adverse effects on your instance.

# Thanks
* This package is based on the [Mastodon module created by Sophie Schiller](https://github.com/sophieschi/scheduled-plugin-mastodon)