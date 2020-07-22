
## What is an API

<img src="https://github.com/kylebot0/weekly-nerd-1920/blob/master/api-2x.png" width="500" height="400">

API stands for Application Programming Interface. At some point or another, most large companies have built APIs for their customers, or for internal use. Each document on the Web is saved on a remote server. After all, a cloud server is not so mystical, it's only a function of a centrally placed device that's configured for receiving requests.
To put this in context, you will operate a server on your desktop that will support the whole website on the Internet (in reality, a local server is what developers use to build websites until they are posted to the public). 
When you type www.facebook.com into your browser, a request is sent to your Facebook remote server. When the response is received, your browser interprets the code and displays the document. 

## How does it work?
To start it off we have 2 different kinds of API.
1. Browser APIs
2. Third-party APIS

#### Browser API
A browser API is built into your web browser, which can access the data from the browser itself and manipulate things with it. As an example you can alter the audio of your browser using the built in Web Audio API, you can alter it's volume, apply effects and more. Most of this is not JavaScript but C++ or Rust. But you can access it via Javascript to manipulate it. 

#### Third-party API
Third-party API are not built into the browser, you can retrieve data from it or access the API using your own code. There are many APIs out there that are Third-party APIs, like Twitter, Spotify, Facebook etc. 


### But how does the Browser API work?
You can access the browser API in several ways by using JavaScript objects. The objects serve as containers for the data the API uses (contained in object properties), and the functionality the API makes available (contained in object methods). Earlier in this article i was talking about the Web Audio API, the API contains several objects you can access. 

- `AudioContext` which represents an audio graph that can be used to manipulate audio playing inside the browser, and has a number of methods and properties available to manipulate that audio.
- `MediaElementAudioSourceNode` which represents an <audio> element containing sound you want to play and manipulate inside the audio context.

#### But what are these objects
You can use the following HTML, we need to make this working using vanilla JavaScript. This way we can access the objects.
```html
<audio src="api.mp3"></audio>
<button class="paused">Play</button>
<input type="range" min="0" max="1" step="0.01" value="1" class="volume">
```

#### Accessing the browser API using JavaScript
Next we need to define the objects in JavaScript. By defining the AudioContext variable we are actually already using the browser API. This API also has multiple methods to get the music started or make it interactive. We are basically almost always using APIs without even knowing we do!
```javascript
const AudioContext = window.AudioContext || window.webkitAudioContext;
const audioCtx = new AudioContext();

// Method of the API
audioCtx.resume();
```

### How does the third-party API work?
We already discussed how the browser API works, which is only in the browser. But third-party APIs need to connect, well you guessed it, to a third-party service. Most third-party APIs also how something called CRUD. With CRUD (which stand for Create, Read, Update, Delete) you can make different kinds of requests. I.E. you can make a new instance, or just retrieve it, maybe delete it if you have to.

#### Retrieving data with a third-party API (Read)

![](https://www.perfomatix.com/wp-content/uploads/2020/02/rest.jpg)

The most simple step of using a CRUD API, is to just read or get some data. Most APIs have this option. To make a request in your node.js server, you can use the axios package. To get the data you can simply call `GET`. Most APIs can also have a `POST`, `PUT` or `DELETE`. But we won't be making those calls, as they are less used. 

```javascript
const axios = require('axios');

// Make a request for a user with a given ID
axios.get('https://ghibliapi.herokuapp.com/films')
  .then(function (response) {
    // handle success
    console.log(response);
  })
  .catch(function (error) {
    // handle error
    console.log(error);
  })
  .then(function () {
    // always executed
  });
```
#### Response
After you've made a call, you often receive a Header with a response code and the data. To understand if your call was succesful, you can check the response code. The most common code, and the one that we're looking for is a 200 (OK). It indicates that we have succesfully gotten the data. Tada you now have made connection with a third-party API.
| Code               | What does it mean?                                                                             |
|--------------------|------------------------------------------------------------------------------------------------|
| 1xx: Informational | Communicates transfer protocol-level information.                                              |
| 2xx: Success       | Indicates that the client’s request was accepted successfully.                                 |
| 3xx: Redirection   | Indicates that the client must take some additional action in order to complete their request. |
| 4xx: Client Error  | This category of error status codes points the finger at clients.                              |
| 5xx: Server Error  | The server takes responsibility for these error status codes.                                  |

## How to setup your own API using express.js

For this small tutorial i'm gonna be using express as a route handler. All you have to do is setup an express server and you're good to go.
#### Setting up your own server
To install express in your own repo simply type in your CLI:

```
npm i express
```

#### Setting up the server with a boilerplate
I have also made a custom boilerplate with everything you need to setup your first route / api
```
git clone https://github.com/kylebot0/express-boilerplate.git
```

#### Defining a route to your API
Setting up an API isn't actually too difficult, if you cloned the repo take a look at app.js
This is your middleware, everything is defined from here. But most important is the routing. 
Here you'll tell the app to go to the indexrouter if you are on the `/` page and to the apiRouter on the `/api` page.
```js
app.use(express.static(path.join(__dirname, 'public')))
    .use('/', indexRouter)
    .use('/api', apiRouter);
```

If you take a look at the apiRouter file, you'll see the code below. Setting up a get function is pretty easy, you just have to say router.get() and it will automatically get that path for you. If you call res.json() next you can actually return the data in json form, instead of a html page.  You can also call fetches in this `get` route and send the data with the `res.json()`. And there you go, you have succesfully made your first API!
```js
const express = require('express');
const router = express.Router();

router.get('/', function(req, res, next) {
    res.json({ api: 'You have made your first api call yay' })
  });

module.exports = router;

```

#### Getting the route in the front-end
To get the route in your front-end you simply have to call a `fetch()` and the path of your api.
```js
async function fetchData() {
    const getUrl = window.location
    const baseUrl = getUrl .protocol + '//' + getUrl.host
    return await fetch(baseUrl + '/api')
        .then(res => res.json())
}
```

## Conclusion
APIs are quite elaborate and can be quite tricky to use. We have 2 kinds of APIs, the browser API or the third-party API. Most of us are already known with third-party APIs, but don't really know what's going on. I hope you got to understand more about how APIs work, and how to use them. Although there is so much more to learn about them.   

## Sources
- https://zellwk.com/blog/crud-express-mongodb/
- https://expressjs.com/
- https://github.com/kylebot0/express-boilerplate
- https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Client-side_web_APIs/Introduction
- https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Client-side_web_APIs/Third_party_APIs
- https://www.taniarascia.com/how-to-connect-to-an-api-with-javascript/
- https://restfulapi.net/http-status-codes/