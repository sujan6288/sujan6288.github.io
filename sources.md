# Sources

[← Back to the article](index.md) · [← Project overview](README.md)

Official project documentation and IETF standards were used as the primary sources. Each entry notes which part of the article it supports.

> [!IMPORTANT]
> Before submitting, open each link and add your own access date in the line below. URLs on documentation sites occasionally move.
>
> **Accessed on:** *[add date]*

## 1. Apache HTTP Server (official)

| # | Source | Supports |
|---|---|---|
| 1 | Apache HTTP Server Project. [Apache HTTP Server Version 2.4 Documentation](https://httpd.apache.org/docs/2.4/) | General Apache features and modules |
| 2 | Apache HTTP Server Project. [Multi-Processing Modules (MPMs)](https://httpd.apache.org/docs/2.4/mpm.html) | Choice of one active MPM; how the MPM is selected |
| 3 | Apache HTTP Server Project. [prefork](https://httpd.apache.org/docs/2.4/mod/prefork.html) | Process-based, non-threaded model |
| 4 | Apache HTTP Server Project. [worker](https://httpd.apache.org/docs/2.4/mod/worker.html) | Hybrid multi-process, multi-threaded model |
| 5 | Apache HTTP Server Project. [event](https://httpd.apache.org/docs/2.4/mod/event.html) | Listener thread and keep-alive handling |
| 6 | Apache HTTP Server Project. [Apache HTTP Server Tutorial: .htaccess files](https://httpd.apache.org/docs/2.4/howto/htaccess.html) | Per-directory configuration and the advice to avoid it when possible |
| 7 | Apache HTTP Server Project. [mod_proxy](https://httpd.apache.org/docs/2.4/mod/mod_proxy.html) | Reverse proxy support |
| 8 | Apache HTTP Server Project. [mod_proxy_balancer](https://httpd.apache.org/docs/2.4/mod/mod_proxy_balancer.html) | Load balancing in Apache |
| 9 | Apache HTTP Server Project. [About Apache](https://httpd.apache.org/ABOUT_APACHE.html) | Project history |
| 10 | Apache Software Foundation. [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0) | Licence of Apache HTTP Server |

## 2. Nginx (official)

| # | Source | Supports |
|---|---|---|
| 11 | Nginx. [nginx documentation](https://nginx.org/en/docs/) | General Nginx features |
| 12 | Nginx. [Beginner's Guide](https://nginx.org/en/docs/beginners_guide.html) | Master and worker process model |
| 13 | Nginx. [Connection processing methods](https://nginx.org/en/docs/events.html) | `epoll`, `kqueue` and event-driven handling |
| 14 | Nginx. [Core functionality](https://nginx.org/en/docs/ngx_core_module.html) | `worker_processes` directive |
| 15 | Nginx. [Using nginx as HTTP load balancer](https://nginx.org/en/docs/http/load_balancing.html) | Round robin, least connections, IP hash |
| 16 | Nginx. [Module ngx_http_proxy_module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html) | Reverse proxy and caching |
| 17 | Nginx. [Module ngx_http_fastcgi_module](https://nginx.org/en/docs/http/ngx_http_fastcgi_module.html) | Passing requests to PHP-FPM through FastCGI |
| 18 | Nginx. [Changes with nginx](https://nginx.org/en/CHANGES) | First public release (2004) and dynamic modules (1.9.11) |
| 19 | Nginx. [License](https://nginx.org/LICENSE) | BSD-style licence |

## 3. Standards (IETF)

| # | Source | Supports |
|---|---|---|
| 20 | Fielding, R., Nottingham, M., Reschke, J. [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) | Methods, status codes, headers |
| 21 | Fielding, R., Nottingham, M., Reschke, J. [RFC 9112: HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112) | Request and response message format |
| 22 | Rescorla, E. [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) | Encryption, integrity and authentication in HTTPS |

## 4. Learning resources

| # | Source | Supports |
|---|---|---|
| 23 | MDN Web Docs. [What is a web server?](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/Web_mechanics/What_is_a_web_server) | Hardware and software meanings of "web server" |
| 24 | MDN Web Docs. [An overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview) | Client-server request and response flow |
| 25 | Apache Friends. [XAMPP](https://www.apachefriends.org/) | XAMPP bundling Apache for local development |

## Note on figures

All diagrams supplied with this post are original SVG illustrations created for this project. They do not use any project logos. No performance statistics are quoted anywhere in the article; readers are advised to benchmark their own workload.
