
## What is an API

<img src="https://github.com/kylebot0/weekly-nerd-1920/blob/master/api-2x.png" width="500" height="400">

API stands for Application Programming Interface. At some point or another, most large companies have built APIs for their customers, or for internal use.
I picture a wide network of linked computers as I talk about the Internet. 
Each document on the Web is saved on a remote server. After all, a cloud server is not so mystical, it's only a function of a centrally placed device that's configured for receiving requests.
To put this in context, you will operate a server on your desktop that will support the whole website on the Internet (in reality, a local server is what developers use to build websites until they are posted to the public). 
When you type www.facebook.com into your browser, a request is sent to your Facebook remote server. When the response is received, your browser interprets the code and displays the document. 

## How to setup an API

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

## Sources
- https://zellwk.com/blog/crud-express-mongodb/
- https://expressjs.com/
- https://github.com/kylebot0/express-boilerplate
