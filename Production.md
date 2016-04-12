This article describes what needs to be done to [run this website](#installation) in production and [configure](#configuration) it to church-specific needs.

## installation

Serving this website for the public should not need a compile step after cloning the repository/downloading a release. Even [configuration](#configuration) should be possible without re-compiling (unless you want to change [less](http://lesscss.org/) variables to enforce your corporate design).

### Angular frontend

[Clone the repository](Development#installation)/grab a release, put it in a folder served by any web server (e.g. [apache](https://httpd.apache.org/), [nginx](http://nginx.org/), [lighttpd](https://www.lighttpd.net/)) and you're done.

### ownCloud backend

The only backend this website needs is an [ownCloud](https://owncloud.org) instance somewhere. Dynamic data (i.e. sermons and downloads) is served from there and accessed via the JSON API ownCloud opens.

> **Disclaimer:** We do not use a publicly available API but the very file sharing API the ownCloud web app uses to display its content. You therefore  
> a) have to be prepared that some day in the future this API changes you have to patch afterwards  
> b) have to open the API to XHR calls from anywhere

To open your API to XHR calls, you have to add 

```htaccess
Header set Accept-Ranges bytes
Header set Access-Control-Allow-Origin "*"
```

to the `.htaccess` file in the root folder of your ownCloud instance. This has to be done *after every update* of ownCloud (see issue [#29](https://github.com/efg-ludwigshafen/efg-ludwigshafen.github.io/issues/29)).

## configuration

### body copy

Write your body copy in the yml files in `./data` (see [Development](Development#copywriting)). If there is a `description:` field, this is usually parsed as [markdown](https://daringfireball.net/projects/markdown/) (you'll recognize the long text &ndash; this is it). If there are `img:` and `poster:`, the `img:` is used for a small image while `poster:` is used for a viewport-spanning background image.

### images

All images are placed in `./assets/img`. Statically "linked" images are called like the directive that links to them (e.g. the `nextpreview` directive uses a `nextpreview.jpg` as background image &ndash; replace that with a picture of your choice and you're done). The logo currently is `claim.svg`. If you can't provide your logo as svg, you'll have to dive into `./src/js/common/headerlogo/efg.headerlogo.tpl.html` and change the path (then you have to re-compile with `npm run build`).

### styles

Styles are pre-compiled using [less](https://lesscss.org). The necessary files are placed in `./src/less` and the main file that requires all other is `./src/less/theme.less` (internally a [bootstrap](http://getbootstrap.com) is compiled in as well). Unless you need to heavily change the appearance of the page, it should be enough to change the variables in `./src/less/_variables.less` (only the ones that don't depend on other variables as well).

### configuration

The app needs to know the ownCloud instance and the Google Calendar to use in order to display sermons/downloads and the calendar. The configuration for that is done in `./data/configuration.yml`.

#### ownCloud

For ownCloud, the canonical url (without schema) of the ownCloud instance (the `host:`) needs to be configured as well as the shared folder ids of the `sermons:` and `downloads:` folder. To find the shared folder id head to the owncloud web application, select a folder and check "Share Link". You get a link like

```
http://cloud.efg-ludwigshafen.de/index.php/s/9VJFv5jmb3JpNXB
       +-----------------------+             +-------------+
                 host                        sharedfolderid
```

#### Google Calendar

For Google Calendar, the calendar ID and an API key are needed. Follow http://fullcalendar.io/docs/google_calendar/ to obtain them.

The `types:` are our way to specify multiple types of events in a single calendar (as we were not able to get [ui-calendar](http://angular-ui.github.io/ui-calendar/) to display more than one calendar). It's hacky, but it works. Here's how:

- The event description *must end* with one of the specified types (or the first one will be used as fallback)
- The types map to css classes, and the class that the type that matches the end of the event description maps to will be applied to the DOM element in the calendar visualization
- In `./src/js/app/eventView/efg.eventView.less` the classes are distinguished (by default each one gets a unique border color)