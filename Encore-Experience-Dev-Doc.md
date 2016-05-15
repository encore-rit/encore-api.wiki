# Encore Development

An overview of the technical setup for each component in the Encore Team Project.

## Overview

| Applications | Repo                 | Tech               | UX Impact                             |
|--------------|----------------------|--------------------|---------------------------------------|
| API          | encore-api           | Node.js Server     | Keep the data flowing between clients |
| Picker       | encore-client/picker | Web app on iMac    | Select the artist to use              |
| Booth        | encore-booth/        | Electron app on TV | Take the pictures                     |
| Editor       | encore-client/editor | Web app on iPad    | Draw on a picture previously taken    |
| Mosaic       | encore-mosaic        | Web app on 4 TVs   | View everyone's pictures              |


## Data flow

```
(x): client
[x]: data structure on server
->: publish data to the server
<-: take data from the server

(Picker)->[Queue]<-(Booth)->[Queue]<-(Editor)->[List]<-(Mosaic)
```

### Picker

*Web app* | iMac 

One `picker` application was setup to let the user enter their 'stage name' and select an artist. After completion it sends a request to create a new user and place them in the 'waiting to take a picture' (internally `TAKERS`) queue on the server.

This allows the application to handle a large number of users waiting at a given time. The main issue with this is that when someone gets bored and exits the physical queue the digital queue doesn't automatically reflect this and needs to be manually updated.


### Booth

*Electron app* | Vertical TV, Arduino Uno, Physical button, and Nikon DSLR

When the booth starts up it takes the next user available from the queue. If a user was currently taking a picture (e.g. the booth was refreshed or crashed in the middle of a session) the server sends back that user, otherwise it sends back the next user in the queue. If no users are available it sets up an event listener to be notified when a new user is added to the queue.

When the booth receives a user it plays a background music video until the user initiates the experience by clicking on a large button (hooked up to the Electron app via the robotic's library `johnny-five`) setup in front of the display. After this it cuts the video and takes three pictures on a loop (using the UNIX tool gPhoto2 flag `--capture-and-download`). After all 3 pictures are taken it shows the user a preview and meanwhile posts them to imgur, adds references to them in the DB, adds the user to the queue of users waiting to edit a picture (internally `EDITORS`), and deletes them from the local filesystem.

After a brief delay it restarts the process.

### Editor

*Web app* | iPad

This can be setup with 1 to N iPads, each iPad displays the list of users waiting to edit identified by their artist/stage name pair. This leaves it up to the users to queue themselves and select their own pictures. The app lets them look at their pictures and select one to edit with a snapchat-esque filter/drawing experience. They can then choose whether to let us share the images, and add an email so we can send them their picture later.

### Mosaic

*Web app* | 4 TVs

A non-interactive display of the 30 latest pictures taken and shared by users, updated on a timed loop.

## API

*Node.js server* | Node.js, MongoDB, Express, Socket.io

The API communicates via HTTP for everything except for queue operations which needed the server to be able to push messages to the client, for these operations Socket.io is used instead.