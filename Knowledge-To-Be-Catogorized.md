# Promise Topic

https://developers.google.com/web/fundamentals/getting-started/primers/promises

1. If a promise has succeeded or failed and you later add a success/failure callback, the correct callback will be called, even though the event took place earlier.
2. Waitting to be picked:
	The difference is subtle, but extremely useful. Promise rejections skip forward to the next then() with a rejection callback (or catch(), since it's equivalent). With then(func1, func2), func1 or func2 will be called, never both. But with then(func1).catch(func2), both will be called if func1 rejects, as they're separate steps in the chain. Take the following:

3. Rejections happen when a promise is explicitly rejected, but also implicitly if an error is thrown in the constructor callback; The same goes for errors thrown in then() callbacks.
4. .catch will also return a promise resolved with the return value of catch call back function if there is. If no return value specified, a promise resolved with undifined value will be returned.
5. Promise.all takes an array of promises and creates a promise that fulfills when all of them successfully complete. You get an array of results (whatever the promises fulfilled to) in the same order as the promises you passed in.

	getJSON('story.json').then(function(story) {
	  addHtmlToPage(story.heading);

	  // Take an array of promises and wait on them all
	  return Promise.all(
	    // Map our array of chapter urls to
	    // an array of chapter json promises
	    story.chapterUrls.map(getJSON) //every JSON will download at uncertain order.
	  );
	}).then(function(chapters) {
	  // Now we have the chapters jsons in order! Loop through…
	  chapters.forEach(function(chapter) {
	    // …and add to the page
	    addHtmlToPage(chapter.html); //在每一个JSON全都收到以后再载入页面
	  });
	  addTextToPage("All done");
	}).catch(function(err) {
	  // catch any error that happened so far
	  addTextToPage("Argh, broken: " + err.message);
	}).then(function() {
	  document.querySelector('.spinner').style.display = 'none';
	})

6. JavaScript is single threaded, meaning that two bits of script cannot run at the same time; they have to run one after another. In browsers, JavaScript shares a thread with a load of other stuff that differs from browser to browser. 

7. Code Exp.

### 所有http请求全部发出，然后按promise原始顺序来把数据展示到页面上
    getJson('story.json').then(function(story) {
      addHtmlToPage(story.heading);

      // Map our array of chapter urls
      // to an array of chapter json promises
      // 下面的story.chapterUrls.map(getJson)返回结果类似[promise1, promise2, promise3] 
      // 三个promise这时已经全部发出http请求了
      return story.chapterUrls.map(getJson).reduce(function(chain, chapterPromise) {
        // Use reduce to chain the promises together,
        // but adding content to the page for each chapter
        return chain.then(function() {
          return chapterPromise;
        }).then(function(chapter) {
          addHtmlToPage(chapter.html);
        });
      }, Promise.resolve()); // array.reduce的初始值
    }).then(function() {
      addTextToPage("All done");
    }).catch(function(err) {
      // catch any error that happened along the way
      addTextToPage("Argh, broken: " + err.message);
    }).then(function() {
      document.querySelector('.spinner').style.display = 'none';
    });
  
### 把所有promise都结成一条链，forEach代码每一次循环都延长了链的长度
    // Start off with a promise that always resolves
    var sequence = Promise.resolve();

    // Loop through our chapter urls
    story.chapterUrls.forEach(function(chapterUrl) {
      // Add these actions to the end of the sequence
      sequence = sequence.then(function() {
        return getJSON(chapterUrl);
      }).then(function(chapter) {
        addHtmlToPage(chapter.html);
      });
    })


8. This is the first time we've seen Promise.resolve(), which creates a promise that resolves to whatever value you give it. If you pass it an instance of Promise it'll simply return it (note: this is a change to the spec that some implementations don't yet follow). If you pass it something promise-like (has a then() method), it creates a genuine Promise that fulfills/rejects in the same way. If you pass in any other value, e.g., Promise.resolve('Hello'), it creates a promise that fulfills with that value. If you call it with no value, as above, it fulfills with "undefined".

# Service Worker Life Cycle

1. url - easy
https://bitsofco.de/the-service-worker-lifecycle/?utm_source=javascriptweekly&utm_medium=email
[CN] http://www.zhimengzhe.com/HTMLjiaocheng/92501.html

2. little bit hard - 
https://developers.google.com/web/fundamentals/instant-and-offline/service-worker/lifecycle

3. https://developers.google.com/web/fundamentals/getting-started/primers/service-workers
note:
	a. This is a chain of promises (caches.open() and cache.addAll()). The event.waitUntil() method takes a promise and uses it to know how long installation takes, and whether it succeeded.

# CacheAPI
https://davidwalsh.name/cache

# FetchEvent

The respondWith() method of the FetchEvent interface is intended for containing code that generates custom responses to the requests coming from the controlled page. This code will resolve by returning a Response or network error to Fetch.