It is important to make sure that both HTTP/1.1 and HTTP/2 act properly in this software. Here we don't care about pipelining and use only regular and multiplexed options. There are two separate classes in CERNVM-FS that test Regular and Multiplexed Downloads(Regular for HTTP/1.1 and Multiplexed for HTTP/2:
* Regular_Test
* Multiplexing_Test

### Testing Regular Download
```
sdf
```