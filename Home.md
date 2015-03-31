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

## How to update a theme

* if only changing SCSS execute `bin/buildout install stylesheets`

* if changing the XSLT either restart adhocracy manually or with supervisord
<pre>$ bin/supervisorctl stop adhocracy
$ bin/paster serve etc/adhocracy.ini</pre>