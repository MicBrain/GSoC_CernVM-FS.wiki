   In order to provide a general definition of multiplexing I am going to use the well-written statement from [Search Networking][web1]:

   **Multiplexing** (or muxing) is a way of sending multiple signals or streams of information over a communications link at the same time in the form of a single, complex signal; the receiver recovers the separate signals, a process called **demultiplexing** (or demuxing).

Multiplexing is used in Networking too. Perhaps, multiplexing is the most powerful feature of HTTP/2 technology. Multiplexing allows to significantly increase the number of HTTP requests that can be sent and responses that can be received asynchronously via a single TCP connection. This feature provides a better performance for the downloading process then we had before for the pipelining functionality from HTTP/1.1. This image is taken from one Stack Overflow [post][web2], which gives a great comparison of multiplexing, pipelining and some other features used in previous technologies: 

![alt tag](https://cloud.githubusercontent.com/assets/5885065/9220436/71a79b46-4097-11e5-93a8-649565b34006.png)

"Trial Download Manager"[web3] section summarizes results of one experiment that demonstrates the real power of multiplexing. 



[web1]: http://searchnetworking.techtarget.com/definition/multiplexing
[web2]: http://stackoverflow.com/questions/10480122/difference-between-http-pipeling-and-http-multiplexing-with-spdy
[web3]: https://github.com/MicBrain/GSoC_CernVM-FS/wiki/Trial-Download-Manager