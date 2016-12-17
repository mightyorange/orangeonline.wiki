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