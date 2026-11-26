<p align="center">
  <img src="banner.svg" alt="Banner reading Web Servers Explained: Understanding Apache and Nginx, with stylised server racks and network nodes" width="100%">
</p>

<h1 align="center">Web Servers Explained</h1>
<h3 align="center"><em>Understanding Apache and Nginx</em></h3>

<p align="center">
  <strong>Author:</strong> Sujan &nbsp;|&nbsp; BCA Technical Blog Assignment &nbsp;|&nbsp; November 2026
</p>

<p align="center">
  <a href="README.md">Project Overview</a> &nbsp;•&nbsp;
  <a href="#table-of-contents">Contents</a> &nbsp;•&nbsp;
  <a href="sources.md">Sources</a>
</p>

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [What is a Web Server?](#2-what-is-a-web-server)
3. [How Does a Web Server Work?](#3-how-does-a-web-server-work)
4. [HTTP and HTTPS](#4-http-and-https)
5. [Apache HTTP Server](#5-apache-http-server)
6. [Nginx](#6-nginx)
7. [Apache vs Nginx Comparison](#7-apache-vs-nginx-comparison)
8. [Real-World Applications](#8-real-world-applications)
9. [Follow One Request](#9-follow-one-request)
10. [Conclusion](#10-conclusion)
11. [References](#11-references)

---

## 1. Introduction

<table border="0" cellspacing="0" cellpadding="12">
<tr>
<td width="40%" valign="top" align="center">

<img src="fig0-introduction-timeline.svg" alt="Timeline showing Apache HTTP Server first released in 1995, Nginx first released in 2004, and both widely used today" width="100%">
<br>
<sub><b>Figure 1.</b> Apache (1995) and Nginx (2004) are two generations of open-source web servers.</sub>

</td>
<td width="60%" valign="top">

When you type a web address and press Enter, your browser starts a brief conversation with a web server. The server receives the request, finds or generates the right content, and sends it back—usually quickly enough that the work goes unnoticed.

Two open-source programs dominate this role: **Apache HTTP Server**, first released in 1995, and **Nginx** (pronounced "engine-x"), first released publicly in 2004. They solve the same basic problem with different designs.

This article unpacks that conversation: what a web server does, how HTTP and HTTPS move data, why Apache and Nginx feel different to configure, and when each one makes sense. No server experience is needed.

</td>
</tr>
</table>

[↑ Back to contents](#table-of-contents)

---

## 2. What is a Web Server?

<table border="0" cellspacing="0" cellpadding="12">
<tr>
<td width="40%" valign="top" align="center">

<img src="fig1-web-server-infrastructure.svg" alt="Diagram of web server infrastructure: a client sends requests to a web server, which reads static files, calls an application, and the application queries a database" width="100%">
<br>
<sub><b>Figure 2.</b> A web server sits between clients and the resources that produce content.</sub>

</td>
<td width="60%" valign="top">

The phrase *web server* can mean two related things. It may mean the computer that stores a site and stays connected to the internet, or the program on that computer that listens for requests and returns responses. Here, the focus is on the program.

A web server typically does four jobs:

- **Serves static content** such as HTML, CSS, JavaScript and images directly from disk.
- **Passes dynamic requests** to an application (PHP, Python or Node.js), which may query a database.
- **Secures traffic** by using TLS certificates for HTTPS.
- **Records activity** in access and error logs for monitoring and debugging.

Both Apache and Nginx run on Linux, the most common hosting platform.

</td>
</tr>
</table>

[↑ Back to contents](#table-of-contents)

---

## 3. How Does a Web Server Work?

<table border="0" cellspacing="0" cellpadding="12">
<tr>
<td width="40%" valign="top" align="center">

<img src="fig2-client-server-communication.svg" alt="Sequence of five steps between client and server: DNS lookup, TCP connection, TLS handshake, HTTP request and HTTP response" width="100%">
<br>
<sub><b>Figure 3.</b> Loading a page is a short conversation in five steps.</sub>

</td>
<td width="60%" valign="top">

Loading a page is less like opening a single file and more like a short, orderly conversation:

1. **DNS lookup:** the browser converts `www.example.com` into an IP address.
2. **TCP connection:** the browser connects to the server, normally on port 80 (HTTP) or 443 (HTTPS).
3. **TLS handshake:** for HTTPS, both sides agree on encryption keys.
4. **HTTP request:** the browser asks for a resource such as `/index.html`.
5. **HTTP response:** the server replies with a status code and the content.

The browser then reads the HTML and usually sends further requests for stylesheets, scripts and images. Modern HTTP versions can reuse one connection for many of these requests.

</td>
</tr>
</table>

[↑ Back to contents](#table-of-contents)

---

## 4. HTTP and HTTPS

<table border="0" cellspacing="0" cellpadding="12">
<tr>
<td width="40%" valign="top" align="center">

<img src="fig3-http-request-response.svg" alt="Example HTTP request with request line and headers above an example HTTP response with a 200 OK status line, headers and HTML body" width="100%">
<br>
<sub><b>Figure 4.</b> An HTTP request (top) and the matching response (bottom).</sub>

</td>
<td width="60%" valign="top">

**HTTP** (Hypertext Transfer Protocol) defines how clients and servers exchange messages. A request contains a method (such as `GET` or `POST`), a path and headers. A response contains a status code, headers and, usually, a body.

Common status codes include `200 OK`, `301 Moved Permanently`, `404 Not Found` and `500 Internal Server Error`.

Plain HTTP is readable to someone who can observe the network path, and it can be altered in transit. **HTTPS** is HTTP protected by **TLS** (Transport Layer Security), which provides:

- **Encryption:** eavesdroppers cannot read the traffic.
- **Integrity:** data cannot be modified unnoticed.
- **Authentication:** a certificate lets the browser verify the server's identity.

Apache and Nginx both support TLS and HTTP/2.

</td>
</tr>
</table>

The sequence below shows the same exchange over time, including the follow-up request a browser makes for a stylesheet.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Web Server
    B->>S: GET /index.html
    S->>S: Find the file or run the application
    S-->>B: 200 OK + HTML
    B->>S: GET /style.css
    S-->>B: 200 OK + CSS
```

[↑ Back to contents](#table-of-contents)

---

## 5. Apache HTTP Server

<table border="0" cellspacing="0" cellpadding="12">
<tr>
<td width="40%" valign="top" align="center">

<img src="fig4-apache-architecture.svg" alt="Apache architecture: a parent process uses one multi-processing module, either prefork with single-threaded processes, worker with multi-threaded processes, or event with a listener thread for idle connections, plus loadable modules" width="100%">
<br>
<sub><b>Figure 5.</b> Apache chooses how to handle connections through a Multi-Processing Module (MPM).</sub>

</td>
<td width="60%" valign="top">

The **Apache HTTP Server** (`httpd`) has been around long enough to become a familiar part of the web. Developed by the Apache Software Foundation and released under the Apache License 2.0, it is valued for flexibility and its large module ecosystem.

**Processing models.** Apache uses *Multi-Processing Modules (MPMs)* to decide how connections are handled. Only one MPM is active at a time:

- **prefork:** several single-threaded processes, each serving one connection at a time. It suits code that is not thread-safe.
- **worker:** several processes, each running multiple threads, so one process can serve many connections.
- **event:** based on worker, but a listener thread manages idle keep-alive connections so worker threads are not tied up waiting.

Which MPM runs depends on the operating system, how Apache was built and how it is configured. It is therefore wrong to say that every Apache server uses one process per request.

**Other features.** Apache loads modules such as `mod_ssl`, `mod_rewrite` and `mod_proxy`. It also supports per-directory `.htaccess` files, which let users change settings without editing the main configuration. This is convenient on shared hosting, but the official documentation advises avoiding them when you can edit the main configuration.

</td>
</tr>
</table>

[↑ Back to contents](#table-of-contents)

---

## 6. Nginx

<table border="0" cellspacing="0" cellpadding="12">
<tr>
<td width="40%" valign="top" align="center">

<img src="fig5-nginx-event-driven.svg" alt="Nginx architecture: a master process manages worker processes, each worker runs an event loop that handles many connections with non-blocking I/O" width="100%">
<br>
<sub><b>Figure 6.</b> Nginx workers each run an event loop that serves many connections.</sub>

</td>
<td width="60%" valign="top">

**Nginx** was created by Igor Sysoev with the problem of many simultaneous connections in mind. It has since become a common front door for applications: it can serve files, terminate HTTPS, cache responses, balance traffic and pass requests to another service. It is released under a BSD-style licence.

**Event-driven architecture.** Nginx runs a *master process* that reads the configuration and manages several *worker processes*. Each worker runs an event loop built on operating-system mechanisms such as `epoll` on Linux and `kqueue` on BSD systems. Because I/O is non-blocking, a worker does not wait on a slow connection: it switches to another connection that is ready.

This avoids dedicating a process or thread to every connection, which helps memory use when many connections are open. The number of workers is usually matched to the number of CPU cores, for example with `worker_processes auto;`.

**Dynamic content.** Nginx does not embed a PHP interpreter. It forwards such requests to an external service such as PHP-FPM through FastCGI. Configuration lives in central files; there is no equivalent of `.htaccess`.

</td>
</tr>
</table>

[↑ Back to contents](#table-of-contents)

---

## 7. Apache vs Nginx Comparison

<table border="0" cellspacing="0" cellpadding="12">
<tr>
<td width="40%" valign="top" align="center">

<img src="fig6-apache-vs-nginx.svg" alt="Comparison matrix of Apache and Nginx covering concurrency model, configuration, dynamic content, modules and common role" width="100%">
<br>
<sub><b>Figure 7.</b> A side-by-side summary of the main design differences.</sub>

</td>
<td width="60%" valign="top">

| Aspect | Apache | Nginx |
|---|---|---|
| **Design** | Process/thread MPMs (prefork, worker, event) | Event-driven master and workers |
| **Configuration** | Main files plus optional `.htaccess` | Central files only |
| **Dynamic content** | `mod_php` (in-process) or PHP-FPM | External backend via FastCGI or proxy |
| **Modules** | Loadable at runtime | Built in, or dynamic modules (since 1.9.11) |
| **Strengths** | Flexibility, rich modules, per-directory control | Many connections, static files, proxying |
| **Trade-offs** | `.htaccess` adds overhead; prefork uses more memory per connection | No per-directory overrides; changes need a reload |

There is no honest one-word answer to “which one is faster?” Hardware, configuration and the type of work matter more than a generic benchmark. Test with your own application before making the call.

</td>
</tr>
</table>

> [!NOTE]
> The two are not rivals in every setup. Many deployments place Nginx in front of Apache and use each for what it does best.

[↑ Back to contents](#table-of-contents)

---

## 8. Real-World Applications

<table border="0" cellspacing="0" cellpadding="12">
<tr>
<td width="40%" valign="top" align="center">

<img src="fig7-reverse-proxy-load-balancing.svg" alt="Three clients connect to one reverse proxy that handles TLS, caching and load balancing, then forwards requests to three backend application servers" width="100%">
<br>
<sub><b>Figure 8.</b> A reverse proxy gives clients one address and spreads requests across backends.</sub>

</td>
<td width="60%" valign="top">

- **Learning and development:** XAMPP, popular for PHP and MySQL practicals, bundles Apache HTTP Server.
- **Shared hosting:** `.htaccess` support lets many customers manage their own sites on one server.
- **Static sites and media delivery:** Nginx serves files efficiently and can cache responses.
- **Reverse proxy:** a server in front of your applications handles HTTPS, caching and access control.
- **Load balancing:** requests are spread across several backends, and a failed backend can be skipped. Nginx offers methods such as round robin, least connections and IP hash; Apache provides this through `mod_proxy_balancer`.
- **Combined stacks:** Nginx handles TLS and static files while Apache runs applications that rely on `.htaccess`.

</td>
</tr>
</table>

The flowchart shows a typical deployment with a reverse proxy in front of several application servers sharing one database.

```mermaid
flowchart LR
    C1[Client A] --> P{{"Reverse proxy<br/>Nginx or Apache"}}
    C2[Client B] --> P
    C3[Client C] --> P
    P --> A1[App server 1]
    P --> A2[App server 2]
    P --> A3[App server 3]
    A1 --> DB[(Database)]
    A2 --> DB
    A3 --> DB
```

[↑ Back to contents](#table-of-contents)

---

## 9. Follow One Request

Here is a useful way to make the ideas less abstract. Imagine a visitor asks for `https://example.com/photos/campus.jpg`:

1. Their browser finds the server address and opens an encrypted connection.
2. Nginx, acting as the public-facing reverse proxy, receives the request and checks whether it has a fresh cached copy of the image.
3. If the image is already cached, Nginx returns it immediately. If not, it fetches it from the application or file store, keeps a copy according to its cache rules, then sends the response.
4. The browser sees a `200 OK` response and displays the image. Meanwhile, the server log records the path, status code and response time.

The same request could be handled by Apache, and many real systems use Apache behind Nginx. What matters is not the brand name at the front, but understanding where the request goes, what work happens there and where a delay or error might be hiding.

[↑ Back to contents](#table-of-contents)

---

## 10. Conclusion

<table border="0" cellspacing="0" cellpadding="12">
<tr>
<td width="40%" valign="top" align="center">

<img src="fig8-choosing-a-server.svg" alt="Three guidance cards: Apache for per-directory control and many modules, Nginx for efficient static serving and many connections, or both combined" width="100%">
<br>
<sub><b>Figure 9.</b> Starting points for choosing between the two servers.</sub>

</td>
<td width="60%" valign="top">

Apache and Nginx are both mature, widely used and actively maintained. Apache is a comfortable choice when flexibility, modules or per-directory control matter. Nginx is especially at home serving static content, proxying applications and keeping many connections moving. The better choice comes down to the application, the team and the workload—and sometimes the answer is both.

**Key takeaways**

- A web server receives HTTP(S) requests and returns responses.
- Apache can use process-based or threaded MPMs; the active one depends on configuration.
- Nginx uses a master process and worker processes with event loops.
- Test with your own workload instead of relying on general claims.

</td>
</tr>
</table>

[↑ Back to contents](#table-of-contents)

---

## 11. References

<table border="0" cellspacing="0" cellpadding="12">
<tr>
<td width="40%" valign="top" align="center">

<img src="fig9-references.svg" alt="Three source categories: official documentation, standards documents called RFCs, and learning resources such as MDN Web Docs" width="100%">
<br>
<sub><b>Figure 10.</b> Official documentation and standards were used as primary sources.</sub>

</td>
<td width="60%" valign="top">

Primary sources are the official project documentation and the IETF standards. Key references:

- Apache HTTP Server Project, [Apache HTTP Server 2.4 Documentation](https://httpd.apache.org/docs/2.4/)
- Apache HTTP Server Project, [Multi-Processing Modules (MPMs)](https://httpd.apache.org/docs/2.4/mpm.html)
- Nginx, [nginx documentation](https://nginx.org/en/docs/)
- Nginx, [Connection processing methods](https://nginx.org/en/docs/events.html)
- IETF, [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- IETF, [RFC 8446: TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)

The complete annotated list is in [sources.md](sources.md).

</td>
</tr>
</table>

[↑ Back to contents](#table-of-contents)

---

<p align="center">
  <sub>Written by Sujan · BCA Technical Blog Assignment · Diagrams are original SVG files included with this post</sub>
</p>
