# Xirang

The goal is to come out a compact Firefox OS system core that variety of projects could build upon it.

## Stat

This project is in planning stat.

## Use scenarios
* kiosk (information desk)
* webcam (foxeye)
* smart simple phone (red circle)
* smart TV
* smart phone (gaia)

## None target
x embedded single purpose device (refer to [janOS](https://github.com/jan-os/janos))

## Minimum viable Features:
* boot to launch a landing web page (the homescreen)
* provide gecko proxy: wrap the emit/receive gecko content events
* able to launch webapps

Feature candidates
* Provide First time usage hook for device setup
* provide app relay: In-app-communication (IAC) between apps
* wrap UI with web component
* hosted system by service worker

### Future
* expand usage from kiosk, webcam, smart simple phone, smart tv, to smart phone.

### Tasks
* Minumum system
* gulp plugin to inject content to html/js file, might be write with espree or [esprima](http://esprima.org/doc/index.html)
* Build script to replace EntryPoint (lazyload list) based on json manifest
* Module manager to manage plug-able modules

## `Imaginary` usage
1. define your devices critical launch path
2. npm/bower install modules to serve your need
3. stack and include them in index.html or add module list in json file
4. run the build script

The build script will inject components in index.html and manifest, lazy load them in correspondent entrypoints and flash code to device.
