### HTTP/2 technology for initial experiments

 <img src="https://cloud.githubusercontent.com/assets/5885065/8153256/adadd870-12df-11e5-93c5-eb27c616223e.png"
 alt="algo Logo" title="algo" align="right" />
As most of you may know HTTP/2 (HTTP/2.0) is the second most popular version of HTTP protocol. The specification of HTTP/2 technology was published as  RFC 7540 in May 2015. HTTP/2 generally supports all of the main characteristics of HTTP/1.1 but aims to be more efficient in several ways. One of the most important functionalities of HTTP/2 is _multiplexing_. In order to test _multiplexing_, it is important to try it on a server that supports HTTP/2. To learn more about multiplexing please check this [section][web0]. Just for the quick note, I would like to mention that according to the guesstimates of Daniel Stenberg(author of curl project, which supports HTTP/2 functionalities), by the end of 2015 we will have HTTP/2 in over 10% of the traffic, and perhaps even 20 or 30% depending on exactly when the other major services (Facebook, Yahoo, etc) switch. If you are interested in these number, you can read this following blog: http://daniel.haxx.se/blog/2015/02/10/http2-is-at-5 . 

### HTTP/2 servers

Currently various groups are trying to implement the configurations of the servers the support HTTP/2. To learn how to write a very simple HTTP/2 server check out this [link][web3]. There are two helpful links that contain information of currently available strong implementations of HTTP/2:
* [Known implementations of HTTP/2][web1] 
* [Servers that support HTTP/2][web2]

Please note that HTTP/2 is becoming more and more popular every day and this list might not be a complete reference of all available implementation. Don't hesitate to contact me if you know any other(new) implementations of HTTP/2 or servers that support HTTP/2 by default. Also most of the servers mentioned above are just experimental versions of HTTP/2 and might contain some bugs and anomalies. If your project/implementation has certain problems with one server, please take a time to test with other servers too. 

[web0]: https://github.com/MicBrain/GSoC_CernVM-FS/wiki/What-is-Multiplexing-%3F
[web1]: https://github.com/http2/http2-spec/wiki/Implementations
[web2]: https://en.wikipedia.org/wiki/HTTP/2#HTTP.2FHTTPS_servers
[web3]: https://nghttp2.org/documentation/tutorial-server.html