# Messaging System

Because of shortage of Web API, we only have system app who can communicate with gecko. If we try to bridge the information from system app to other apps. We can have a light-weight system app who only acts as a messenger between gecko and apps. This is a trial to test this kind of architecture.

## Philosophy

We view apps as service daemon in this system app. All apps are registered as a list of service, like `rc.d`.

There are 3 types of services provided by system: daemon, module, app
* daemon: sysapp runs without visual presentation
* sysapp: embedded iframe, can communicate with system with postMessage
* app: sysapp runs in different process

The communication between services is handled by system app, like a message hub. All services have a dedicated connection with system app. Messages from services or gecko are viewed the same and pumping through all services. To prevent message overflowing, services may have a filter to receive specific kinds of messages.

## Loading and creation

The sequence in service list is the sequence they are loaded. In linux's rc.d, it executes the executable one by one in sequence. Like rc.d, system app loads a service and wait for the first ping back from service. Once a service pinged back, system app loads next service.

In this kind of design, a service should ping back ASAP if it wants to let other services run in parallel.

## Messaging

System app uses postMessage to all services. A service can use window.onmessage to receive the data. A service may use '''app://system.gaiamobile.org''' or '''*''' at origin field.

The first message is a string whose value is '''ping'''. A service should send '''pong''' once it feels everything is cool.