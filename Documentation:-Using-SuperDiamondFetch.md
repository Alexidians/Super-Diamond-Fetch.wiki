Here you will learn how to use SuperDiamondFetch.

here you can see an example:  
`var resp = await SuperDiamondFetch("https://example.com/api/endpoint",{`  
                `method: "GET", //POST, GET_CURL (The GET Request in curl. may not function correctly), HEAD, OPTIONS, CONNECT, GET`  
                `body: "", //The body data. type determined By bodyType.`  
                `headers: {}, //headers in a json like {"header": "value"}`  
                `timeout: 10000, //timeout timer for the request`  
                `credentials: "same-origin", //whether to include data like cookies. "include" (include cookies), "same-origin" (only if on same origin), "none" (do not include cookies)`  
                `bodyType: "JSON", //type of data to be send. "JSON", "FormData"`  
                `hide_ip: false, //Whether or not to hide the ip. true, false`  
                `redirects: {`  
                    `follow: false, //whether or not to follow redirects. get response of last redirect followed. or a 300. true, false`  
                    `follow_amount: -1 //the maximum amount of redirects to follow. -1 for infinite following.`  
                `},`  
                `caching: {`  
                    `read: false, //whether or not to read from chaching. true, false`  
                    `write: false, //whether or not to write to chache. true, false`  
                    `type: "origin" //the type of chaching. "global" (for all devices. and all origins.), "origin" (similar to global. but per origin), "local" (not always available), "origin-local" (not always available), "indexedDB" (uses SuperDiamondStore), "SuperDiamondStore"`  
                `},`  
                `AutoRetry: {`  
                    `enable: false, //whether or not to enable AutoRetry Integration.`  
                    `MaxRetry: Infinity //max AutoRetry retries.`  
                `}`  
            `})`  

Now the response:  
`{`  
    `"ok": true, //whether or not the request is sucesfull. true, false`  
    `"status": 200, //status code of request`  
    `"statusText": "OK", //status text of request. "OK", "Error"`  
    `"url": "https://example.com/api/endpoint", //the requested url.`  
    `"headers": {`  
        `"string": "HTTP/1.1 301 Moved Permanently\r\nServer: nginx\r\nDate: Sun, 16 Jun 2024 14:58:27 GMT\r\nContent-Type: text/html; charset=iso-8859-1\r\nContent-Length: 309\r\nConnection: close\r\nLocation: http://example.com/api/endpoint\r\nCache-Control: max-age=0\r\nExpires: Sun, 16 Jun 2024 14:58:27 GMT",`  
        `"array": [`  
            `"HTTP/1.1 301 Moved Permanently",`  
            `"Server: nginx",`  
            `"Date: Sun, 16 Jun 2024 14:58:27 GMT",`  
            `"Content-Type: text/html; charset=iso-8859-1",`  
            `"Content-Length: 309",`  
            `"Connection: close",`  
            `"Location: http://example.com/api/endpoint",`  
            `"Cache-Control: max-age=0",`  
            `"Expires: Sun, 16 Jun 2024 14:58:27 GMT"`  
        `],`
        `"json": {`  
            `"HTTP/1.1 301 Moved Permanently": null,`  
            `"Server": "nginx",`  
            `"Date": "Sun, 16 Jun 2024 14:58:27 GMT",`  
            `"Content-Type": "text/html; charset=iso-8859-1",`  
            `"Content-Length": "309",`  
            `"Connection": "close",`  
            `"Location": "http://example.com/api/endpoint",`  
            `"Cache-Control": "max-age=0",`  
            `"Expires": "Sun, 16 Jun 2024 14:58:27 GMT"`  
        `}`  
    `},`  
    `"body": "<!DOCTYPE HTML PUBLIC \"-//IETF//DTD HTML 2.0//EN\">\n<html><head>\n<title>301 Moved Permanently</title>\n</head><body>\n<h1>Moved Permanently</h1>\n<p>The document has moved <a href=\"https://example.com/api/endpoint\">here</a>.</p>\n<hr>\n<address>Apache Server at http://example.com/api/endpoint Port 443</address>\n</body></html>\n",`  
    `"reader": { //functions to read the data by type`  
      `"arrayBuffer": function(),`  
      `"blob": function(),`  
      `"customBlob": function(type),`  
      `"formData": function(),`  
      `"json": function(),`  
      `"text": function(),`  
    `},`  
    `"SuperDiamondFetch": fetchResp() //this will contain the response of the request sent to the SuperDiamondFetch procesor.`  
`}`  


Notes:  
where diplsaying the function. it contains default params that will be automatically filled if not given.  
the example response has a different url requested. in code. it will get the real url requested.  
the chaching feature does not store the "SuperDiamondFetch" property of response.  
autoretry integration requires the AutoRetry extension "SuperDiamondFetch".  