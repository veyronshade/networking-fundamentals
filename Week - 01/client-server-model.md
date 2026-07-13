# Client-Server Model

## The Problem

If two computers want to communicate...

How do they know who requests information?

Who provides it?

This is where the Client-Server Model comes in.

---

## What is a Client?

A client is simply a host(computer) that have software installed which enables it to request and display the information obtained from the server.

Examples; 
- Chrome
- Firefox
- Edge
- Outlook

The important thing is that the software determines the role—not the computer itself.

---

## What is a Server?

A server is simply a computer running software that provides resources when requested.

Examples include; 
- Web Server
- Mail Server
- File Server

Again...

The software installed determines the role.

---

## Important Observation

One computer can become;
- Client
- Server
- Both

depending on the software installed.

This completely changed how I used to think about "servers."

---

## Communication Flow

User

↓

Browser

↓

DNS

↓

Server

↓

HTTP Request

↓

HTTP Response

↓

Browser renders HTML, CSS and JavaScript

↓

Web Page

---

## Things I Found Interesting

HTTP is stateless.

Browsers create sessions using cookies and Session IDs to make websites remember users.

That explains why websites can keep users logged in even though HTTP itself forgets previous requests.

---

## Real-world Example

Typing

https://google.com

starts a chain involving

``` 
Browser

↓

DNS

↓

HTTP

↓

Server

↓

HTML

↓

Browser Rendering

↓

Displayed Webpage
```

---
Something worth noting is that;

No single protocol does everything.

Every protocol performs one specific job.

---

## Key Takeaway
One misconception I had was believing that a server was a special type of computer. 
After studying the client-server model, I realized the software installed determines 
whether a host acts as a client, server, or both. That changed how I think about 
networking.