## Cors
```
// enabling CORS for any unknown origin(https://xyz.example.com/) 
app.use(cors()); //Enable All CORS Requests
```
There might be a case where only a certain number of unknown origins should be allowed to access resources from our server, and we need to protect our server from the potential intruder(any URL not following same-origin policy) due to confidentiality. Here we will enable CORS requests for a certain number of origins as shown below :});
```
var corsOptions = {
  origin: 'http://example.com',
  optionsSuccessStatus: 200 // some legacy browsers (IE11, various SmartTVs) choke on 204
}
app.use(cors(corsOptions));
```
Preflight request - enabled by default
```
app.options('*', cors()) // include before other routes
```
Whitelisting some domains
```
var allowedOrigins = ['http://localhost:3000',
                      'http://yourapp.com'];
app.use(cors({
  origin: function(origin, callback){
    // allow requests with no origin 
    // (like mobile apps or curl requests)
    if(!origin) return callback(null, true);
    if(allowedOrigins.indexOf(origin) === -1){
      var msg = 'The CORS policy for this site does not ' +
                'allow access from the specified Origin.';
      return callback(new Error(msg), false);
    }
    return callback(null, true);
  }
}));
```
By default, only 6 response headers are exposed over CORS:
Cache-Control, Content-Language, Content-Type, Expires, Last-Modified, Pragma
If you want to expose other headers, you can use the exposed headers option:
```
app.use(cors({
  origin: 'http://localhost',
  exposedHeaders: ['Content-Length', 'X-Foo', 'X-Bar'],
  credentials: true,
  methods: ['GET', 'PUT', 'POST']
}));
```

## Helmet
By default, Helmet sets the following headers:
```
import helmet from "helmet";
app.use(helmet());
```
* [Content-Security-Policy](https://github.com/helmetjs/helmet#content-security-policy): A powerful allow-list of what can happen on your page which mitigates many attacks
* [Cross-Origin-Opener-Policy](https://github.com/helmetjs/helmet#cross-origin-opener-policy): Helps process-isolate your page
* [Cross-Origin-Resource-Policy](https://github.com/helmetjs/helmet#cross-origin-resource-policy): Blocks others from loading your resources cross-origin
* [Origin-Agent-Cluster](https://github.com/helmetjs/helmet#origin-agent-cluster): Changes process isolation to be origin-based
* [Referrer-Policy](https://github.com/helmetjs/helmet#referrer-policy): Controls the [Referer](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referer) header
* [Strict-Transport-Security](https://github.com/helmetjs/helmet#strict-transport-security): Tells browsers to prefer HTTPS
* [X-Content-Type-Options](https://github.com/helmetjs/helmet#x-content-type-options): Avoids [MIME sniffing](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types#mime_sniffing)
* [X-DNS-Prefetch-Control](https://github.com/helmetjs/helmet#x-dns-prefetch-control): Controls DNS prefetching
* [X-Download-Options](https://github.com/helmetjs/helmet#x-download-options): Forces downloads to be saved (Internet Explorer only)
* [X-Frame-Options](https://github.com/helmetjs/helmet#x-frame-options): Legacy header that mitigates [clickjacking](https://en.wikipedia.org/wiki/Clickjacking) attacks
* [X-Permitted-Cross-Domain-Policies](https://github.com/helmetjs/helmet#x-permitted-cross-domain-policies): Controls cross-domain behavior for Adobe products, like Acrobat
* [X-Powered-By](https://github.com/helmetjs/helmet#x-powered-by): Info about the web server. Removed because it could be used in simple attacks
* [X-XSS-Protection](https://github.com/helmetjs/helmet#x-xss-protection): Legacy header that tries to mitigate [XSS attacks](https://developer.mozilla.org/en-US/docs/Glossary/Cross-site_scripting), but makes things worse, so Helmet disables it
```
// This sets custom options for the
// Content-Security-Policy header.
app.use(
  helmet({
    contentSecurityPolicy: {
      directives: {
        "script-src": ["'self'", "example.com"],
      },
    },
  }),
);
```
## Cross-site scripting (XSS)
Cross-site scripting (XSS) is a security exploit which allows an attacker to inject into a website malicious client-side code. This code is executed by the victims and lets the attackers bypass access controls and impersonate users.
These attacks succeed if the Web app does not employ enough validation or encoding. The user's browser cannot detect the malicious script is untrustworthy, and so gives it access to any cookies, session tokens, or other sensitive site-specific information, or lets the malicious script rewrite the [HTML](https://developer.mozilla.org/en-US/docs/Glossary/HTML) content.
Example:
Suppose there's a website with a search feature that allows users to search for products by entering keywords. The website displays the search results on a page without properly sanitizing or escaping user input.
