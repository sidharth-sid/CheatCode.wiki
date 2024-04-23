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