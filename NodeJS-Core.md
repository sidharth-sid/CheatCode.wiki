## Body-parser middleware
Body-parser is the Node.js body-parsing middleware. It is responsible for parsing the incoming request bodies in a middleware before you handle it. 
bodyParser was added back to Express in release 4.16.0, because people wanted it bundled with Express like before. That means you don't have to use bodyParser.json() anymore if you are on the latest release. You can use express.json() instead.

```
app.use(bodyParser.json());
app.use(bodyParser.urlencoded({ extended: true })); // No need separate library for express >4.16v


app.use(express.json()); //parse incoming request bodies with a Content-Type of application/json
app.use(express.urlencoded({ extended: false })); //This line configures the body-parser middleware to parse incoming request bodies with a Content-Type of application/x-www-form-urlencoded.

//false if you don't want to parse nested body objects and thus use query string  library, only strings and arrays will be parsed
//true it will use qs library
```

## Promises
They provide a more structured way of handling asynchronous code compared to traditional callback functions.
Promises have three possible states : Pending , Fulfilled & Rejected

### Promise.all()
The Promise.all() static method takes an iterable of promises as input and returns a single [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise). This returned promise fulfills when all of the input's promises fulfill (including when an empty iterable is passed), with an array of the fulfillment values. It rejects when any of the input's promises rejects, with this first rejection reason.
```
const promise1 = Promise.resolve(3);
const promise2 = 42;
const promise3 = new Promise((resolve, reject) => {
  setTimeout(resolve, 100, 'foo');
});

Promise.all([promise1, promise2, promise3]).then((values) => {
  console.log(values);
}); 
// Expected output: Array [3, 42, "foo"]
```
It is typically used when there are multiple related asynchronous tasks that the overall code relies on to work successfully — all of whom we want to fulfill before the code execution continues.

### Promise.allSettled()
Promise.all() will reject immediately upon any of the input promises rejecting. In comparison, the promise returned by [Promise.allSettled()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/allSettled) will wait for all input promises to complete, regardless of whether or not one rejects. Use allSettled() if you need the final result of every promise in the input iterable.
```
const promise1 = Promise.resolve(3);
const promise2 = new Promise((resolve, reject) =>
  setTimeout(reject, 100, 'foo'),
);
const promises = [promise1, promise2];

Promise.allSettled(promises).then((results) =>
  results.forEach((result) => console.log(result.status)),
);

// Expected output:
// "fulfilled"
// "rejected"
```
The Promise.allSettled() method is one of the [promise concurrency](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise#promise_concurrency) methods. Promise.allSettled() is typically used when you have multiple asynchronous tasks that are not dependent on one another to complete successfully, or you'd always like to know the result of each promise.
### Promise.any()
The Promise.any() static method takes an iterable of promises as input and returns a single [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise). This returned promise fulfills when any of the input's promises fulfills, with this first fulfillment value. It rejects when all of the input's promises reject (including when an empty iterable is passed), with an [AggregateError](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/AggregateError) containing an array of rejection reasons.
```
const promise1 = Promise.reject(0);
const promise2 = new Promise((resolve) => setTimeout(resolve, 100, 'quick'));
const promise3 = new Promise((resolve) => setTimeout(resolve, 500, 'slow'));

const promises = [promise1, promise2, promise3];

Promise.any(promises).then((value) => console.log(value));

// Expected output: "quick"
```
This method is useful for returning the first promise that fulfills. It short-circuits after a promise fulfills, so it does not wait for the other promises to complete once it finds one.

### Promise.race()
Also, unlike [Promise.race()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/race), which returns the first settled value (either fulfillment or rejection), this method returns the first fulfilled value. This method ignores all rejected promises up until the first promise that fulfilled.
```
const promise1 = new Promise((resolve, reject) => {
  setTimeout(resolve, 500, 'one');
});

const promise2 = new Promise((resolve, reject) => {
  setTimeout(resolve, 100, 'two');
});

Promise.race([promise1, promise2]).then((value) => {
  console.log(value);
  // Both resolve, but promise2 is faster
});
// Expected output: "two"
```
It's useful when you want the first async task to complete, but do not care about its eventual state (i.e. it can either succeed or fail).

## Process & Threads
The processes in a computer are all the programs that are running and interacting with the processor. When starting a process, the operating system allocates memory and resources for its execution. 
* Every process initially starts with a single main thread.
* A process is composed of one or more threads.
* A process can instantiate other processes called subprocesses.
Threads within the same process share the same memory space and resources, including the same event loop.Also they can access the same data structures and variables. This shared memory model can lead to race conditions and other concurrency issues if not properly synchronized. Libraries like libuv, which underpins Node.js, use threads internally for handling asynchronous I/O operations. 
## clusters
* Clusters are a feature in Node.js that allow you to create multiple instances of a Node.js process, each running on a separate CPU core or system CPU.
* Clusters are typically used to achieve horizontal scaling and load balancing by distributing incoming connections or requests across multiple instances of a Node.js application.
* Each instance of a Node.js application in a cluster operates independently and may run on a separate CPU core or system CPU.
* Clusters are managed by a master process, which forks child processes to create multiple instances of the Node.js application.
* Clusters are implemented using the built-in cluster module in Node.js, which provides APIs for creating, managing, and communicating with child processes in a cluster.
## child process
In Node.js, child processes allow you to execute other processes (commands or scripts) from within your Node.js application. 
Some features to highlight of these methods in Nodejs:
* Inherit from EventEmitter: Therefore, they allow you to listen to events like error , close andmessage .
* Stdio standard: Additionally, the 3 stdio standards can be used as stdin , stdout y stderr .
#### child_process.exec
The exec method spawns a new shell process and proceeds with executing commands in that shell.
Use Cases:
* Suitable for running simple shell commands or scripts that do not produce a large amount of output.
* Useful when you need to capture the output of the command/script in its entirety, such as parsing or processing it afterward.
```
const { exec } = require('child_process');
exec('ping google.com', (error, stdout, stderr) => {
  
  if (error) {
    console.error(`error: ${error.message}`);
    return;
  }
if (stderr) {
    console.error(`stderr: ${stderr}`);
    return;
  }
console.log(`stdout:\n${stdout}`);
});
```
#### child_process.spawn
The spawn method creates a new process by executing a command with stream manipulation. This method is intended for working with intensive workloads.
The child process communicates with the parent process by writing data to its stdout stream and reading data from its stdin stream.
The parent process communicates with the child process by writing data to its stdin stream and reading data from its stdout and stderr streams.
Use Cases:
* Ideal for long-running processes or when you need to interact with the process in real-time, such as streaming stdout/stderr or sending input to the child process.
* Useful for running commands or scripts that produce a large amount of output or run for an extended period.
```
const { spawn } = require('child_process');
 const pythonEngine = spawn('python3', [
      scriptPath,
      userId,
      host,
      user,
      password,
      database,
      isOnboarding,
      limit,
    ]);

    pythonEngine.stdout.on('data', (data) => {
      resolve(users);
    });

    pythonEngine.stderr.on('data', (data) => {
      logger.error(data, 'pythonEngine', {userId});
      reject(data);
    });

    pythonEngine.on('close', (code) => {
      if(code){
        logger.error(`child process exited with code ${code}`);
      }
    });

    pythonEngine.on('error', function(err) {
      logger.error(err, 'PythonExecuteScript')
    });

```

#### child_process.fork
child_process.fork() is a variant of child_process.spawn() allowing communication between parent and child via send(). It facilitates the isolation of compute-heavy tasks from the main event loop, but numerous child processes can impact performance due to each having its own memory.
With fork, communication between the parent and child processes is achieved through a message-passing mechanism.
The child process has a built-in process.send() method to send messages to the parent process.
The parent process also has a send() method available on the child object to send messages to the child process.
child_process.fork in Node.js is specifically designed to fork child processes running JavaScript code within the Node.js runtime. It is not intended for executing non-JavaScript scripts, such as Python scripts.
Use Cases:
* Used to create new instances of the Node.js runtime, each with its own event loop and memory space.
* Ideal for creating multiple instances of a Node.js application for scalability or parallel processing.
```
// parent.js
const { fork } = require('child_process');

// Fork a new Node.js process
const childProcess = fork('child.js');

// Send a message to the child process
childProcess.send('Hello from parent process!');

// Listen for messages from the child process
childProcess.on('message', (msg) => {
  console.log('Parent received message:', msg);
});

```
```
// child.js
process.on('message', (msg) => {
  console.log('Child received message:', msg);
  process.send('Hello from child process!');
});
```
#### child_process.execFile
Use Cases:
* Similar to exec but more efficient for running executable files directly without involving the shell.
* Useful when you want to execute a specific executable file with arguments.
```
const { execFile } = require('node:child_process');
const child = execFile('node', ['--version'], (error, stdout, stderr) => {
  if (error) {
    throw error;
  }
  console.log(stdout);
});
```

## Worker Threads
worker_threads module is designed for running JavaScript code in parallel threads within a single Node.js process. It allows you to create multiple threads that share the same memory space and communicate with each other using a message-passing mechanism. Threads created with worker_threads share the same memory space and resources, allowing them to access the same data structures and variables. However, they run in separate JavaScript execution contexts, providing better isolation than sharing memory directly between threads.Threads created with worker_threads communicate with each other using a message-passing API similar to the one used with child_process. They can send and receive messages asynchronously using the postMessage() and on('message') methods.
```
const worker = require('node:worker_threads'); 
```
If this thread is a [Worker](https://nodejs.org/api/worker_threads.html#class-worker), this is a [MessagePort](https://nodejs.org/api/worker_threads.html#class-messageport) allowing communication with the parent thread. Messages sent using parentPort.postMessage() are available in the parent thread using worker.on('message'), and messages sent from the parent thread using worker.postMessage() are available in this thread using parentPort.on('message').

##  Promises & Observables
A promise represents the eventual completion (or failure) of an asynchronous operation and its resulting value. They are commonly used for network requests, file I/O, or other asynchronous tasks where there is only one result. Promises do not support cancellation out of the box. Once a promise is created, it will continue to execute until it settles, regardless of whether the consumer is still interested in its result.

An observable is a data stream that emits multiple values over time, potentially asynchronously. Observables can represent a single value, multiple values, or an infinite stream of values. Observables can be subscribed to, and subscribers receive notifications for each emitted value, as well as notifications for completion or error. They are particularly useful for handling events, user input, or any data that changes over time. Observables support cancellation through the use of subscriptions. When a subscriber unsubscribes from an observable, it stops receiving notifications from that observable, allowing resources to be released and potentially stopping ongoing asynchronous operations.

##  crypto & bcrypt 
The crypto module is a built-in Node.js module that provides cryptographic functionality. It offers a wide range of cryptographic operations, including encryption, decryption, hashing, digital signatures, and more. It is a low-level API that allows you to perform various cryptographic operations using different algorithms, such as AES, RSA, SHA, HMAC, and others. However, it does not include specific functionality for hashing passwords securely, which is where the bcrypt module comes into play. The bcrypt module is a third-party library for Node.js that provides a convenient way to hash passwords securely. It offers a simple API for generating salted password hashes and comparing passwords against previously hashed values.