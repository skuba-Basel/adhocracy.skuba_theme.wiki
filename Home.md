Welcome to the adhocracy.skuba_theme wiki!

## How to change to the adhocracy user on the server

    $ sudo -u adhocracy -s


## How to set the proxy

Before certain operations the proxy must be set manually as follows (e.g. see [this issue](https://github.com/skuba-Basel/adhocracy.skuba_theme/issues/2#issuecomment-84593530) )

    $ export http_proxy=http://proxy.unibas.ch:3128 && export https_proxy=http://proxy.unibas.ch:3128

## Buildout

Read the `INSTALLATION.rst` file in the root directory

Note that to keep settings beyond buildouts you should set them into `buildout-my.cfg`, not in `etc/adhocracy.ini`

## How to include a theme in the build

Add the following to buildout.cfg:

1. on top below `extends =` activate the line `buildouts/adhocracy_theming.cfg` by removing the hash

2. add as separate sections (i.e. just before another some section block `[<someName>]`)

<pre>
[adhocracy_code]
relative_theme_dir = src/adhocracy.skuba_theme/adhocracy/skuba_theme

[sources] 
adhocracy.skuba_theme = git https://github.com/liqd/adhocracy.skuba_theme
</pre>

The [sources] part is only necessary if the theme repository should be checked out to 
`src/adhocracy.skuba_theme`

When the buildout is run, this Diazo should be installed alongside.

## How to update the skuba theme

* Change to the adhocracy user

* go to the adhocracy directory

* to update the source, recompile the stylesheets and restart the server type `cd src/adhocracy.skuba_theme/ && git pull && cd ../.. && bin/buildout install stylesheets && bin/supervisorctl reload`

## Changes to the codebase

execute `bin/buildout -c buildout-my.cfg && bin/supervisorctl reload` if other changes were made to the code base such as updating the translations

## How to make a created user an admin

get the username from the profile page, e.g. if the "about" page is at 
`https://unsere.skuba.ch/user/bezator/about` then the username is `bezator`
then on the console in the directory
`bin/adhocpy scripts/make_user_admin.py etc/adhocracy.ini <username>`
