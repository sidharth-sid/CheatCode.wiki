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
These attacks succeed if the Web app does not employ enough validation or encoding. The user's browser cannot detect the malicious script is untrustworthy, and so gives it access to any cookies, session tokens, or other sensitive site-specific information, or lets the malicious script rewrite the HTML content.
Example:
Suppose there's a website with a search feature that allows users to search for products by entering keywords. 
An attacker exploits this vulnerability by injecting a malicious script into the search input field. For example, the attacker enters the following JavaScript code into the search field:
```
<script>alert('XSS Attack!');</script>
```
### Prevention
To prevent XSS attacks, web developers should implement proper input validation, output encoding, and sanitization techniques. Input validation ensures that user-supplied data meets the expected format and constraints, while output encoding escapes special characters to prevent script execution. Additionally, using Content Security Policy (CSP) headers can mitigate the risks associated with XSS attacks by restricting the sources from which content can be loaded.

## Referer header: Privacy and security concerns
The [Referer](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referer) (sic) header contains the address of a request (for example, the address of the previous web page from which a link to the currently requested page was followed, or the address of a page loading an image or other resource). This has many fairly innocent uses, including analytics, logging, or optimized caching.

The [Referrer-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referrer-Policy) header on your server to control what information is sent through the [Referer](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referer) header. For example, a directive of no-referrer would omit the Referer header entirely. The referrerpolicy attribute on HTML elements that are in danger of leaking such information (such as [<img>](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img) and [<a>](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a)). This can for example be set to no-referrer to stop the Referer header being sent altogether.

## Strict-Transport-Security
The HTTP Strict-Transport-Security response header (often abbreviated as [HSTS](https://developer.mozilla.org/en-US/docs/Glossary/HSTS)) informs browsers that the site should only be accessed using HTTPS, and that any future attempts to access it using HTTP should automatically be converted to HTTPS.

An example scenario
You log into a free Wi-Fi access point at an airport and start surfing the web, visiting your online banking service to check your balance and pay a couple of bills. Unfortunately, the access point you're using is actually a hacker's laptop, and they're intercepting your original HTTP request and redirecting you to a clone of your bank's site instead of the real thing. Now your private data is exposed to the hacker.

Strict Transport Security resolves this problem; as long as you've accessed your bank's website once using HTTPS, and the bank's website uses Strict Transport Security, your browser will know to automatically use only HTTPS, which prevents hackers from performing this sort of man-in-the-middle attack.

## X-Content-Type-Options
The X-Content-Type-Options response HTTP header is a marker used by the server to indicate that the [MIME types](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types) advertised in the [Content-Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type) headers should be followed and not be changed. The header allows you to avoid [MIME type sniffing](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types#mime_sniffing) by saying that the MIME types are deliberately configured.

## X-Frame-Options
The X-Frame-Options [HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP) response header can be used to indicate whether a browser should be allowed to render a page in a [<frame>](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/frame), [<iframe>](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe), [<embed>](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/embed) or [<object>](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/object). Sites can use this to avoid [click-jacking](https://developer.mozilla.org/en-US/docs/Web/Security/Types_of_attacks#click-jacking) attacks, by ensuring that their content is not embedded into other sites.

## X-XSS-Protection
The HTTP X-XSS-Protection response header was a feature of Internet Explorer, Chrome and Safari that stopped pages from loading when they detected reflected cross-site scripting ([XSS](https://developer.mozilla.org/en-US/docs/Glossary/Cross-site_scripting)) attacks. These protections are largely unnecessary in modern browsers when sites implement a strong [Content-Security-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy) that disables the use of inline JavaScript