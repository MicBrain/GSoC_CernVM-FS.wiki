### General Description
It is vital to make sure that both HTTP/1.1 and HTTP/2 act properly in this software. Here we don't care about pipelining and use only regular and multiplexed options. There are two separate classes in CERNVM-FS that test Regular and Multiplexed Downloads (Regular for HTTP/1.1 and Multiplexed for HTTP/2):
* Regular_Test
* Multiplexing_Test

This text provides a very brief description for those two classes and sample codes for testing them. Both classes are in a download namespace. 

### Regular Download
#### Class Structure 
*Regular_Test* class has two separate constructors(all other member methods are private):
* **Regular_Test(JobInfo*)** - takes a pointer to a JobInfo object and completes the whole download process for a single file,
* **Regular_Test(std::vector<JobInfo*>)** - takes a vector of JobInfo objects and completes the whole download process for multiple files.

```
/** Gives the opporunity to test file downloads using regular 
 * option (without pipelining or multiplexing).
 */
class Regular_Test {
public:
    Regular_Test(JobInfo*);
    Regular_Test(std::vector<JobInfo*>);
private:
    double download_single_regular(char*);
    void getting_started();
    double truncate_double(double, int);
    static void handle_easy_error(CURLcode, std::string);
    static size_t write_callback(void*, size_t, size_t, FILE*);
};
```
#### Testing Regular Download
Here is an one easy sample code you can use to test Regular_Test class. 
```
  std::string *brr = new std::string("http://textfiles.com/100/914bbs.txt");
  std::string *grr = new std::string("http://textfiles.com/100/914bbs.txt");
  std::string *vrr = new std::string("http://textfiles.com/100/914bbs.txt");
  
  download::JobInfo info1 = download::JobInfo(brr);
  download::JobInfo info2 = download::JobInfo(grr);
  download::JobInfo info3 = download::JobInfo(vrr);
  
  download::JobInfo *add1;
  add1 = &info1;
  download::JobInfo *add2;
  add2 = &info2;
  download::JobInfo *add3;
  add3 =  &info3;
  
  download::Regular_Test test1 = download::Regular_Test(add1);
  download::Regular_Test test2 = download::Regular_Test(add2);
  download::Regular_Test test3 = download::Regular_Test(add3);
  
  std::vector<download::JobInfo*> information;
  information.push_back(add1);
  information.push_back(add2);
  information.push_back(add3);
  
  download::Regular_Test mainTester = download::Regular_Test(information);
```

### Multiplexed Download
#### Class Structure 
*Multiplexing_Test* has one constructor(all other member methods are private):
* **Multiplexing_Test(JobInfo*, int)** - takes a JobInfo object and completes the download process on a number of files(the number is specified by the second argument of the constructor). 
```
/** Gives the opporunity to test file downloads using multiplexing 
 * option (using HTTP2).
 */
class Multiplexing_Test {
public:
    Multiplexing_Test(JobInfo*, int);
private:
    static void *curl_hnd[NUM_HANDLES];
    static int num_transfers;
    static int hnd2num(CURL*);
    static void dump(const char*, int, unsigned char*, size_t, char);
    static int my_trace(CURL*, curl_infotype, char*, size_t, void*);
    static void setup(CURL*, int, JobInfo*);
};
```

#### Testing Multiplexed Download
This is an example for testing Multiplexing_Test. Here it should download the file only once. 
```
  std::string *brr = new std::string("http://textfiles.com/100/914bbs.txt");
  download::JobInfo info1 = download::JobInfo(brr);
  download::JobInfo *add1;
  add1 = &info1;
    
  download::Multiplexing_Test multip = download::Multiplexing_Test(add1, 1);
```