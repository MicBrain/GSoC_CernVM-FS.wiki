### What is Download Manager?

   "Download Manager" is a functional software application that allows users to play with three various choices for requesting files from the server. Those choices are <Regular Request> without any fancy attributes, <Pipelined Request> using HTTP/1.1 technology and <Multiplexed Request> using HTTP/2 technology. This package is an experimental collection of C++ and C programs that helps us to test the speed of downloading various files using HTTP connection. You can find the source code of this program in this [link][web1].

### Software Requirements

   Currently this software is guaranteed to run perfectly on Ubuntu OS. During the development of this project, the official version of libcurl that supports HTTP/2 was not available yet and that is why I manually installed curl package from the git repo: https://github.com/bagder/curl. The next version (7.43.0) of libcurl will become the first official version to support multiplexed transfers over HTTP/2. Also note that you then need nghttp2 version 1.0.0 or later.
   In order to test "Multiplexed Request" functionality of this Download Manager you need to create an operational  server that supports HTTP/2 protocol. Some recommended HTTP/HTTPS servers that support HTTP/2 are:
   * OpenLiteSpeed 1.3.11 and 1.4.8
   * LiteSpeed Web Server 5.0
   * Akamai Edge Servers support

### Some results after the experiments

   Here you can find some results that can help us to compare the speeds of downloading files using Regular, Pipelined and Multiplexed Requests. For this specific experiment I created a public server that includes 2.000.000 files each containing 4Kb of memory.

| Number of Files  | Regular Request (avg. time) | Pipelined Request (avg. time) | Multiplexed Request (avg. time) |
| :--------------: | :-------------: | :---------------: | :-----------------: |
|       5          | 1.1869 seconds  | 0.6267 seconds    | 0.0328 seconds       |
|      10          | 2.4187 seconds  | 1.1357 seconds    | 0.0619 seconds        |
|      25          | 5.7115 seconds  | 3.3981 seconds    | 0.0989 seconds       |
|      50          | 10.7404 seconds | 6.5168  seconds   | 0.1978 seconds       |
|     100          | 19.9996 seconds | 12.1113 seconds   | 7.976 seconds       |
|     200          | 42.6127 seconds | 22.9481 seconds   | 15.234 seconds      |
|     250          | 50.8068 seconds | 27.8424 seconds   | 18.675 seconds      |
|     500          | 99.6116 seconds | 53.8454 seconds   | 37.946 seconds      |
|    1000          | 198.677 seconds | 103.712 seconds   | 79.347 seconds      |

   And here is the graphical representation of the results:


![alt tag](https://cloud.githubusercontent.com/assets/5885065/7952929/14d63b54-0972-11e5-8e35-f37d72b6be46.png)

[web1]: https://github.com/MicBrain/Trial-Download-Manager