This article covers the setup of a [local development environment](#getting-started) as well as [copywriting](#copywriting), [deploying](#deploying) and a birds-eye overview of the [application architecture](#architecture).

## getting started

### prerequisites

- [git](https://git-scm.com/) (wohoo, we're on GitHub, who'd think of that)
- [node](https://nodejs.org/en/) (with npm)
- [Graphicsmagick](www.graphicsmagick.org) (e.g. via `brew install graphicsmagick`)
- an [ownCloud](https://owncloud.org/) instance somewhere (with `Access-Control-Allow-Origin: *` enabled, see [Production](Production))
- an editor of your choice (e.g. [Atom](https://atom.io), [Brackets](https://brackets.io) or [VSCode](https://code.visualstudio.com/))

### installation

With all prerequisites installed run the below commands in a terminal/cmd of your choice:

```bash
# first clone our repository to your computer:
git clone https://github.com/efg-ludwigshafen/efg-ludwigshafen.github.io.git
# then go into the folder…
cd efg-ludwigshafen.github.io
# …and install all dependencies
npm i
```

### development build

To develop, change files (mainly in `./src`) with your editor. In parallel, run the below command in your terminal/cmd

```bash
npm start
```

and visit [localhost:8000](http://localhost:8000) to see a local copy of our website with your changes fed in live.

## copywriting

Content copy is written in [yml](http://www.yaml.org/) files placed in `./data`. They follow the generic pattern of being ids mapped to content for that id. On the top-most level you can expect a route for each id for each file that renders the content mapped to that id.

An example:

```yml
# file: data/foo.yml
bar:
  name: Hugo

baz:
  name: Willi
```

should lead to two routes `#!/foo/bar` and `#!/foo/baz` that show *Hugo* (#!/foo/bar) and *Willi* (#!/foo/baz) in some way.

You can expect a "schema" at the beginning of each yml file that explains what content can be mapped to the ids.

## deploying

The actual website efg-ludwigshafen.de is hosted by a germany-based web hoster
where we only have FTP access to the server machine. To minimize the pain of
deploying the current state to the production server, it is recommended to
create [git hooks](https://git-scm.com/book/uz/v2/Customizing-Git-Git-Hooks):

```bash
# content of file: .git/hooks/pre-push
npm install
npm run build
ncftpput -R -u {{user}} -p {{password}} {{host}} {{root-folder}} {vendor,main}.min.{js,css}
ncftpput -R -u {{user}} -p {{password}} {{host}} {{root-folder}} index.html
ncftpput -R -A -u {{user}} -p {{password}} {{host}} {{root-folder}}/assets assets
ncftpput -R -u {{user}} -p {{password}} {{host}} {{root-folder}}/data data
```

```bash
# execute this once
brew install ncftp
ln -s .git/hooks/pre-push .git/hooks/post-merge
```

If you don't know user/password/host/root-folder you might not be in a
position where you should know them. But if you feel you should, kindly ask
[dominikschreiber](http://github.com/dominikschreiber).

## architecture

When a browser requests the web application (which is an Angular 1 single page application), it generally requests `./index.html`, which then loads all additional files. The actual html/js is spread across `./src/js`, split into `./src/js/app` (which contains single views/routes and "preview" directives to give a preview to the view on the index page) and `./src/js/common` (which contains directives/services/filters that can (and should) be reused). Images are placed in `./assets/img` and are automatically resized to different sizes for responsive image loading.

Don't wrap your head around other files, they are there for the build (or temporary build results) and barely need to be updated. If you have to: a [Grunt](http://gruntjs.com/) build is triggered by [npm scripts](https://docs.npmjs.com/misc/scripts) that creates `./(vendor|main).min.(css|js)(.map)?` which are referenced in `./index.html` and contain everything from `./src` and `./node_modules`.