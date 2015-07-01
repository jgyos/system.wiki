# JGYOS

The goal is to come out a compact Firefox OS system core that variety of projects could build upon it.

## Design philosophy

Front-end Developer friendly, `use best-of-breed web technologies` such as gulp and es6 module to build code and manage modules. Wrap hardware support into `plug-able modules` and turn UI module as `web component`, so developer could reuse them to `build your own device`.

## Stat

This project is in planning stat.

## Use scenarios
* embedded single purpose device (refer to [janOS](https://github.com/jan-os/janos))
* ipcam (foxeye)
* kiosk (information desk)
* smart simple phone (red square)
* smart TV
* smart phone (gaia)


## Vision
* expand usage from kiosk, webcam, smart simple phone, smart tv, to smart phone and more.


## Minimum viable Features:

* 1st phase: embedded single purpose device
  * Minimum system: boot to launch a landing web page (the homescreen)
  * provide gecko proxy: wrap the emit/receive gecko content events

* 2nd phase: hardware feature support
  * hardware module support
  * gulp plugin to inject content to html/js file, might be write with espree or [esprima](http://esprima.org/doc/index.html)
  * Build script to replace EntryPoint (lazyload list) based on json manifest

* 3rd phase: kiosk (information desk)
  * able to launch webapps
  * window management
  * app window wrap in web component

* 4rd phase: input-able kiosk
  * alert/confirm/input dialogs
  * keyboard

Feature candidates
* Provide First time usage hook for device setup
* bower install modules
* provide app relay: In-app-communication (IAC) between apps
* wrap UI with web component
* hosted system by service worker
* Module manager to manage plug-able modules


## `Imaginary` usage
1. define your devices critical launch path
2. npm/bower install modules to serve your need
3. stack and include them in index.html or add module list in json file
4. run the build script

The build script will inject components in index.html and manifest, lazy load them in correspondent entrypoints and flash code to device.
