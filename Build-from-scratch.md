
## Building

In case you want to make changes to CATS and want to build new versions, there are a few 
additional steps to perform.

Ensure that you have [Git](http://git-scm.com/downloads) and [Node.js](http://nodejs.org/) installed.

Clone a copy of the CATS repo:

```
git clone https://github.com/jbaron/cats.git
```

Change to the cats directory:

```
cd cats
```

Install NW.js, TypeScript and the module dependencies:

```
npm install -g nwjs
npm install
```

Then run the following to build:

```
npm run build
```
