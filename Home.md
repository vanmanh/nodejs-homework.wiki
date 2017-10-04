# TechTeam - Training - Node JS?How to control async in Node JS
Tiny Link: http://cptl.corp.yahoo.co.jp/x/potDUg Skip to end of metadata
Created by ????? ???, last modified on Sep 26, 2017 Go to start of metadata

What are callbacks?

Callbacks are just the name of a convention for using JavaScript functions. There isn't a special thing called a 'callback' in the JavaScript language, it's just a convention. Instead of immediately returning some result like most functions, functions that use callbacks take some time to produce a result. The word 'asynchronous', aka 'async' just means 'takes some time' or 'happens in the future, not right now'. Usually callbacks are only used when doing I/O, e.g. downloading things, reading files, talking to databases, etc.
When you call a normal function you can use its return value:
```
function multiplyTwoNumbers(a, b) {
    return a * b;
}
  
var result = multiplyTwoNumbers(5, 10)
console.log(result)
// 50 gets printed out
However, functions that are async and use callbacks don't return anything right away.
var http = require('http');
var fs = require('fs');
 
var downloadPhoto = function(url) {
  var file = fs.createWriteStream('./file.jpg');
  var request = http.get(url, function(response) {
    response.pipe(file);
    file.on('finish', function() {
      file.close();
    });
  });
}
 
var photo = downloadPhoto('http://i3.ytimg.com/vi/J---aiyznGQ/mqdefault.jpg')
console.log(photo);
```
In this case the jpg might take a very long time to download, and you don't want your program to pause (aka 'block') while waiting for the download to finish.
Instead, you store the code that should run after the download is complete in a function. This is the callback! You give it to the downloadPhoto function and it will run your callback (e.g. 'call you back later') when the download is complete, and pass in the photo (or an error if something went wrong).
```
var http = require('http');
var fs = require('fs');
 
var downloadPhoto = function(url, callback) {
  var file = fs.createWriteStream('./file.jpg');
  var request = http.get(url, function(response) {
    response.pipe(file);
    file.on('finish', function() {
      file.close(callback(file.path)); // close() is async, call callback after close completes.
    });
  });
}
 
var url = 'http://i3.ytimg.com/vi/J---aiyznGQ/mqdefault.jpg';
downloadPhoto(url, handlePhoto);
  
function handlePhoto(path) {
    console.log("Download finished : ", path);
}
  
console.log('Download started');
 ```
The biggest hurdle people have when trying to understand callbacks is understanding the order that things execute as a program runs. In this example three major things happen. First the handlePhoto function is declared, then the downloadPhoto function is invoked and passed the handlePhoto as its callback, and finally 'Download started' is printed out.
Note that the handlePhoto is not invoked yet, it is just created and passed as a callback into downloadPhoto. But it won't run until downloadPhoto finishes doing its task, which could take a long time depending on how fast the Internet connection is.
This example is meant to illustrate two important concepts:
The handlePhoto callback is just a way to store some things to do at a later time
The order in which things happen does not read top-to-bottom, it jumps around based on when things complete
What is "callback hell"?

Asynchronous JavaScript, or JavaScript that uses callbacks, is hard to get right intuitively. A lot of code ends up looking like this:
```
var fs = require('fs');
var gm = require('gm').subClass({imageMagick: true});
 
var source = "./images/";
var dest = "./new_images/";
 
var widths = [100, 300, 400];
 
fs.readdir(source, function (err, files) {
  if (err) {
    console.log('Error finding files: ' + err)
  } else {
    files.forEach(function (filename, fileIndex) {
      console.log(filename)
      gm(source + filename).size(function (err, values) {
        if (err) {
          console.log('Error identifying file size: ' + err)
        } else {
          console.log(filename + ' : ' + values)
          aspect = (values.width / values.height)
          widths.forEach(function (width, widthIndex) {
            height = Math.round(width / aspect)
            console.log('resizing ' + filename + 'to ' + height + 'x' + height)
            this.resize(width, height).write(dest + 'w' + width + '_' + filename, function(err) {
              if (err) console.log('Error writing file: ' + err)
            })
          }.bind(this))
        }
      })
    })
  }
})
```
See the pyramid shape and all the }) at the end? Eek! This is affectionately known as callback hell.
The cause of callback hell is when people try to write JavaScript in a way where execution happens visually from top to bottom. Lots of people make this mistake! In other languages like C, Ruby or Python there is the expectation that whatever happens on line 1 will finish before the code on line 2 starts running and so on down the file. As you will learn, JavaScript is different.
How do I fix callback hell?

Callback hell is caused by poor coding practices. Luckily writing better code isn't that hard!
You only need to follow three rules:
*  1. Keep your code shallow

Here is some messy browser JavaScript that uses browser-request to make an AJAX request to a server:
```
var form = document.querySelector('form')
form.onsubmit = function (submitEvent) {
  var name = document.querySelector('input').value
  request({
    uri: "http://example.com/upload",
    body: name,
    method: "POST"
  }, function (err, response, body) {
    var statusMessage = document.querySelector('.status')
    if (err) return statusMessage.value = err
    statusMessage.value = body
  })
}
```

This code has two anonymous functions. Let's give em names!
```
var form = document.querySelector('form')
form.onsubmit = function formSubmit (submitEvent) {
  var name = document.querySelector('input').value
  request({
    uri: "http://example.com/upload",
    body: name,
    method: "POST"
  }, function postResponse (err, response, body) {
    var statusMessage = document.querySelector('.status')
    if (err) return statusMessage.value = err
    statusMessage.value = body
  })
}
```
As you can see naming functions is super easy and has some immediate benefits:
makes code easier to read thanks to the descriptive function names
when exceptions happen you will get stacktraces that reference actual function names instead of "anonymous"
allows you to move the functions and reference them by their names
Now we can move the functions to the top level of our program:
```
document.querySelector('form').onsubmit = formSubmit
 
function formSubmit (submitEvent) {
  var name = document.querySelector('input').value
  request({
    uri: "http://example.com/upload",
    body: name,
    method: "POST"
  }, postResponse)
}
 
function postResponse (err, response, body) {
  var statusMessage = document.querySelector('.status')
  if (err) return statusMessage.value = err
  statusMessage.value = body
}
```
Note that the function declarations here are defined at the bottom of the file. This is thanks to function hoisting.
* 2. Modularize

This is the most important part: Anyone is capable of creating modules (aka libraries). To quote Isaac Schlueter (of the node.js project): "Write small modules that each do one thing, and assemble them into other modules that do a bigger thing. You can't get into callback hell if you don't go there."
Let's take out the boilerplate code from above and turn it into a module by splitting it up into a couple of files. I'll show a module pattern that works for either browser code or server code (or code that works in both):
Here is a new file called formuploader.js that contains our two functions from before:
 ```
module.exports.submit = formSubmit
 
function formSubmit (submitEvent) {
  var name = document.querySelector('input').value
  request({
    uri: "http://example.com/upload",
    body: name,
    method: "POST"
  }, postResponse)
}
 
function postResponse (err, response, body) {
  var statusMessage = document.querySelector('.status')
  if (err) return statusMessage.value = err
  statusMessage.value = body
}
```
The module.exports bit is an example of the node.js module system which works in node, Electron and the browser using browserify. I quite like this style of modules because it works everywhere, is very simple to understand and doesn't require complex configuration files or scripts.
Now that we have formuploader.js (and it is loaded in the page as a script tag after being browserified) we just need to require it and use it! Here is how our application specific code looks now:
var formUploader = require('formuploader')
document.querySelector('form').onsubmit = formUploader.submit
Now our application is only two lines of code and has the following benefits:
easier for new developers to understand -- they won't get bogged down by having to read through all of the formuploader functions
formuploader can get used in other places without duplicating code and can easily be shared on github or npm
* 3. Handle every single error

There are different types of errors: syntax errors caused by the programmer (usually caught when you try to first run the program), runtime errors caused by the programmer (the code ran but had a bug that caused something to mess up), platform errors caused by things like invalid file permissions, hard drive failure, no network connection etc. This section is only meant to address this last class of errors.
The first two rules are primarily about making your code readable, but this one is about making your code stable. When dealing with callbacks you are by definition dealing with tasks that get dispatched, go off and do something in the background, and then complete successfully or abort due to failure. Any experienced developer will tell you that you can never know when these errors happen, so you have to plan on them always happening.
With callbacks the most popular way to handle errors is the Node.js style where the first argument to the callback is always reserved for an error.
```
var fs = require('fs')
 
fs.readFile('/Does/not/exist', handleFile)
 
function handleFile (error, file) {
   if (error) return console.error('Uhoh, there was an error', error)
   // otherwise, continue on and use `file` in your code
}
```
Having the first argument be the error is a simple convention that encourages you to remember to handle your errors. If it was the second argument you could write code like function handleFile (file) { } and more easily ignore the error.
Code linters can also be configured to help you remember to handle callback errors. The simplest one to use is called standard. All you have to do is run $ standard in your code folder and it will show you every callback in your code with an unhandled error.
Summary

Don't nest functions. Give them names and place them at the top level of your program
Use function hoisting to your advantage to move functions 'below the fold'
Handle every single error in every one of your callbacks. Use a linter like standard to help you with this.
Create reusable functions and place them in a module to reduce the cognitive load required to understand your code. Splitting your code into small pieces like this also helps you handle errors, write tests, forces you to create a stable and documented public API for your code, and helps with refactoring.
Promise

Basic Promise Usage

The new Promise() constructor should only be used for legacy async tasks, like usage of setTimeout or XMLHttpRequest. A new Promise is created with the new keyword and the promise provides resolve and reject functions to the provided ```
callback:
```
var p = new Promise(function(resolve, reject) {
     
    // Do an async task async task and then...
 
    if(/* good condition */) {
        resolve('Success!');
    }
    else {
        reject('Failure!');
    }
});
 
p.then(function() {
    /* do something with the result */
}).catch(function() {
    /* error :( */
})
```
It's up to the developer to manually call resolve or reject within the body of the callback based on the result of their given task. A realistic example would be converting XMLHttpRequest to a promise-based task:

```
function get(url) {
  // Return a new promise.
  return new Promise(function(resolve, reject) {
    // Do the usual XHR stuff
    var req = new XMLHttpRequest();
    req.open('GET', url);
 
    req.onload = function() {
      // This is called even on 404 etc
      // so check the status
      if (req.status == 200) {
        // Resolve the promise with the response text
        resolve(req.response);
      }
      else {
        // Otherwise reject with the status text
        // which will hopefully be a meaningful error
        reject(Error(req.statusText));
      }
    };
 
    // Handle network errors
    req.onerror = function() {
      reject(Error("Network Error"));
    };
 
    // Make the request
    req.send();
  });
}
 
// Use it!
get('story.json').then(function(response) {
  console.log("Success!", response);
}, function(error) {
  console.error("Failed!", error);
});
```
Sometimes you don't need to complete an async tasks within the promise -- if it's possiblethat an async action will be taken, however, returning a promise will be best so that you can always count on a promise coming out of a given function. In that case you can simply call Promise.resolve() or Promise.reject() without using the new keyword. For example:
```
var userCache = {};
 
function getUserDetail(username) {
  // In both cases, cached or not, a promise will be returned
 
  if (userCache[username]) {
    // Return a promise without the "new" keyword
    return Promise.resolve(userCache[username]);
  }
 
  // Use the fetch API to get the information
  // fetch returns a promise
  return fetch('users/' + username + '.json')
    .then(function(result) {
      userCache[username] = result;
      return result;
    })
    .catch(function() {
      throw new Error('Could not find user: ' + username);
    });
}
 ```
Since a promise is always returned, you can always use the then and catch methods on its return value!
then

All promise instances get a then method which allows you to react to the promise.  The first then method callback receives the result given to it by the resolve() call:
```
new Promise(function(resolve, reject) {
    // A mock async action using setTimeout
    setTimeout(function() { resolve(10); }, 3000);
})
.then(function(result) {
    console.log(result);
});
 
// From the console:
// 10
The then callback is triggered when the promise is resolved.  You can also chain thenmethod callbacks:
 
new Promise(function(resolve, reject) {
    // A mock async action using setTimeout
    setTimeout(function() { resolve(10); }, 3000);
})
.then(function(num) { console.log('first then: ', num); return num * 2; })
.then(function(num) { console.log('second then: ', num); return num * 2; })
.then(function(num) { console.log('last then: ', num);});

// From the console:
// first then:  10
// second then:  20
// last then:  40
 ```
ach then receives the result of the previous then's return value.
If a promise has already resolved but then is called again, the callback immediately fires. If the promise is rejected and you call then after rejection, the callback is never called.
catch

The catch callback is executed when the promise is rejected:
```
new Promise(function(resolve, reject) {
    // A mock async action using setTimeout
    setTimeout(function() { reject('Done!'); }, 3000);
})
.then(function(e) { console.log('done', e); })
.catch(function(e) { console.log('catch: ', e); });

// From the console:
// 'catch: Done!'
```
What you provide to the reject method is up to you. A frequent pattern is sending an Error to the catch:
 
```
reject(Error('Data could not be found'));
Promise.all
```
Think about JavaScript loaders:  there are times when you trigger multiple async interactions but only want to respond when all of them are completed -- that's where Promise.all comes in.  The Promise.all method takes an array of promises and fires one callback once they are all resolved:
```
Promise.all([promise1, promise2]).then(function(results) {
    // Both promises resolved
})
.catch(function(error) {
    // One or more promises was rejected
});
```
An perfect way of thinking about Promise.all is firing off multiple AJAX (via fetch) requests at one time:
```
var request1 = fetch('/users.json');
var request2 = fetch('/articles.json');

Promise.all([request1, request2]).then(function(results) {
    // Both promises done!
});
```
You could combine APIs like fetch and the Battery API since they both return promises:
 ```
Promise.all([fetch('/users.json'), navigator.getBattery()]).then(function(results) {
    // Both promises done!
});
```
Dealing with rejection is, of course, hard. If any promise is rejected the catch fires for the first rejection:
```
var req1 = new Promise(function(resolve, reject) {
    // A mock async action using setTimeout
    setTimeout(function() { resolve('First!'); }, 4000);
});
var req2 = new Promise(function(resolve, reject) {
    // A mock async action using setTimeout
    setTimeout(function() { reject('Second!'); }, 3000);
});
Promise.all([req1, req2]).then(function(results) {
    console.log('Then: ', results);
}).catch(function(err) {
    console.log('Catch: ', err);
});
```
// From the console:
// Catch: Second!
Promise.all will be super useful as more APIs move toward promises.
Promise.race

Promise.race is an interesting function -- instead of waiting for all promises to be resolved or rejected, Promise.race triggers as soon as any promise in the array is resolved or rejected:
```
var req1 = new Promise(function(resolve, reject) {
    // A mock async action using setTimeout
    setTimeout(function() { resolve('First!'); }, 8000);
});
var req2 = new Promise(function(resolve, reject) {
    // A mock async action using setTimeout
    setTimeout(function() { resolve('Second!'); }, 3000);
});
Promise.race([req1, req2]).then(function(one) {
    console.log('Then: ', one);
}).catch(function(one, two) {
    console.log('Catch: ', one);
});
```
// From the console:
// Then: Second!
A use case could be triggering a request to a primary source and a secondary source (in case the primary or secondary are unavailable).
Get Used to Promises

Promises have been a hot topic for the past few years (or the last 10 years if you were a Dojo Toolkit user) and they've gone from a JavaScript framework pattern to a language staple.  It's probably wise to assume you'll be seeing most new JavaScript APIs being implemented with a promise-based pattern...
...and that's a great thing!  Developers are able to avoid callback hell and async interactions can be passed around like any other variable.  Promises take some time getting used to be the tools are (natively) there and now is the time to learn them!
Like???? ?? likes this
No labels Edit Labels
1 Comment

 User icon: hcuong
????? ???

Cu?ng g?i các b?n thêm v? Promise , Cu?ng tham kh?o th?y hay
https://kipalog.com/posts/Javascript--Promise---Loi-hua-ngot-ngao--P-1
https://kipalog.com/posts/Javascript--Promise---Loi-hua-ngot-ngao--P-2
Hi?n t?i ES6 dã support Async / Await , các b?n có th? tham kh?o ? dây
Nó s? giúp các b?n x? lý t?t hon v? Asynchronous processing
https://kipalog.com/posts/JS--async-await-don-gian
Còn dây là bài t?p, https://partner.git.corp.yahoo.co.jp/tbv-training-nodejs/workshop-01
Các b?n t?o brand chính là username c?a các b?n nhé
Ex : hcuong@yahoo-corp.jp -> hcuong
M?i bài là m?t file js nhé
Deadline : 06 Oct 2017 
Sau khi làm xong, các b?n vui lòng n?p bài t?i dây 
http://cptl.corp.yahoo.co.jp/pages/viewpage.action?pageId=1365677329
LÀM BÀI Ð? HI?U, KHÔNG PH?I Ð? Ð?I PHÓ NÊN CÁC B?N Ð?NG COPY BÀI C?A NHAU NHÉ
Thank you


# workshop-01
## Bài t?p s? 1
B?n hãy s?a do?n code phía du?i d? in ra k?t qu? dúng

```javascript
var list = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

for (var i = 0; i < list.length; i++) {
    var number = list[i];
    getTypeOfNumber(number, function(type) {
        console.log("The number "+ number +" is " + type);
    });
}

function getTypeOfNumber(number, callback) {
    setTimeout(function() {
        var type = (number % 2) ? "even" : "odd";
        callback(type);
    }, 100);
}
```

---
## Bài t?p s? 2
Ðo?n code phía du?i dang g?p các v?n d?
- folder images không t?n t?i, hãy t?o folder b?ng code
- "throw er; // Unhandled 'error' event"
- B? l?i b?t d?ng b? khi ghi log
- Ðang b? tình tr?ng callback hell
Vui lòng x? lý chúng

```javascript
var http = require('http');
var fs = require('fs');
 
var urls = [
    'http://www.planwallpaper.com/static/cache/bf/7c/bf7c742e96dd0452aa42677ecb1c90d6.jpg',
    'http://www.planwallpaper.com/static/cache/ad/14/ad14b19481081657f6028fbeb7566bfa.jpg',
    'http://www.planwallpaper.com/static/cache/7c/8b/7c8bcdf118ef10e348acb5c11bced5fa.jpg'
];

console.log('Download started');

for (var i = 0; i < urls.length; i++) {
    var url = urls[i];
    var file_name = "./images/" + url.substr(url.lastIndexOf('/') + 1);
    var file = fs.createWriteStream(file_name);
    http.get(url, function(response) {
        response.pipe(file);
        file.on('finish', function() {
            file.close(function() {
                console.log("Download success : ", url);
            });
        });
    });
}

console.log('Download finished');
```

---
## Bài tập 3
Ðo?n code phía du?i dang g?p các v?n d?
- folder new_images không t?n t?i, hãy t?o folder b?ng code
- Ðang b? tình tr?ng callback hell
- Hãy dùng Promise d? x? lý b?t d?ng và callback hell
Vui lòng x? lý chúng

```javascript
var fs = require('fs');
var gm = require('gm').subClass({imageMagick: true});

var source = "./images/";
var dest = "./new_images/";

var widths = [100, 300, 400];

fs.readdir(source, function (err, files) {
  if (err) {
    console.log('Error finding files: ' + err)
  } else {
    files.forEach(function (filename, fileIndex) {
      console.log(filename)
      gm(source + filename).size(function (err, values) {
        if (err) {
          console.log('Error identifying file size: ' + err)
        } else {
          console.log(filename + ' : ' + values)
          var aspect = (values.width / values.height)
          widths.forEach(function (width, widthIndex) {
            var height = Math.round(width / aspect)
            console.log('resizing ' + filename + 'to ' + height + 'x' + height)
            this.resize(width, height).write(dest + 'w' + width + '_' + filename, function(err) {
              if (err) console.log('Error writing file: ' + err)
            })
          }.bind(this))
        }
      })
    })
  }
})
```





