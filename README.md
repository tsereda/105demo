# Lecture 2: From Packets to Pages
## Hands-On Web Development Demo

This is the complete demo application for **Lecture 2** of Internet Week. It demonstrates HTTP, forms, cookies, and full-stack web development using Flask.

---

## 🚀 Quick Start

### Prerequisites
- Python 3.7 or higher
- A web browser (Chrome/Firefox recommended for DevTools)
- (Optional) Wireshark for packet inspection

### Installation

1. **Clone or download this repository**

2. **Install Flask:**
```bash
pip install -r requirements.txt
```

Or install directly:
```bash
pip install Flask
```

3. **Run the server:**
```bash
python demo_app.py
```

4. **Open your browser:**
```
http://localhost:5000
```

---

## 📚 Demo Features

### 1. Hello World (`/hello`)
- Simplest possible HTTP response
- **What to inspect:** Basic GET request, plain text response

### 2. Dynamic Content (`/dynamic`)
- Server-generated HTML with current timestamp
- **What to inspect:** Template variables, dynamic HTML generation

### 3. Form Submission (`/form-demo`)
- POST request with form data
- **What to inspect:** Form data in request body, POST method in headers

### 4. Cookies & Sessions (`/cookie-demo`)
- Login system using cookies
- Visit counter stored in cookies
- **What to inspect:** 
  - DevTools → Application → Cookies
  - `Set-Cookie` header in responses
  - `Cookie` header in requests

### 5. Guestbook (`/guestbook`)
- Full application combining forms + cookies + state
- **What to inspect:** Multiple requests working together

### 6. Request Inspector (`/inspect`)
- See all HTTP headers sent by your browser
- **What to inspect:** User-Agent, Accept headers, cookies

### 7. JSON API (`/api/status`)
- RESTful API endpoint returning JSON
- **What to inspect:** `Content-Type: application/json` header

### 8. HTTP Status Codes (`/error-demo`)
- Trigger 404 and 500 errors
- **What to inspect:** Error status codes in Network tab

---

## 🔍 How to Inspect Traffic

### Using Browser DevTools (F12)

#### Network Tab:
1. Open DevTools (F12 or Right-click → Inspect)
2. Go to **Network** tab
3. Check "Preserve log" so requests don't disappear
4. Navigate through the demo
5. Click any request to see:
   - **Headers:** Request/response headers
   - **Payload:** Form data (for POST requests)
   - **Response:** Server's response body
   - **Timing:** How long each phase took

#### Application Tab:
1. Open DevTools → **Application** tab
2. Expand **Cookies** → `http://localhost:5000`
3. See all cookies set by the application
4. You can manually edit or delete cookies here!

### Using Wireshark

1. **Start capture:**
   - Open Wireshark
   - Select the **Loopback** interface (lo0 or Loopback)
   - Start capture

2. **Filter traffic:**
   ```
   tcp.port == 5000
   ```
   Or:
   ```
   http
   ```

3. **Navigate the demo:**
   - Visit different pages
   - Submit forms
   - Watch packets appear in Wireshark

4. **Inspect packets:**
   - Click any packet
   - Look for TCP handshake (SYN, SYN-ACK, ACK)
   - Find HTTP packets (GET, POST requests)
   - Right-click → Follow → HTTP Stream to see full conversation

---

## 🎯 What You'll Learn

### Layer 7 (Application Layer)
- HTTP protocol structure
- Request methods (GET, POST)
- Status codes (200, 404, 500)
- Headers (User-Agent, Content-Type, Set-Cookie)

### Layer 4 (Transport Layer)
- TCP connection establishment (three-way handshake)
- Port numbers (5000 in this case)
- Connection management

### Full-Stack Concepts
- **Frontend:** HTML, forms, browser behavior
- **Backend:** Python/Flask, routing, request handling
- **State Management:** Cookies for stateful web despite HTTP being stateless

### Security Awareness
- All HTTP traffic is plaintext (visible in Wireshark)
- Why HTTPS/TLS is essential
- Cookie security attributes

---

## 🛠️ Project Structure

```
.
├── demo_app.py              # Main Flask application
├── requirements.txt         # Python dependencies
├── README.md               # This file
└── templates/              # HTML templates
    ├── index.html          # Home page with navigation
    ├── dynamic.html        # Dynamic content demo
    ├── form.html           # Form submission demo
    ├── greeting.html       # Form response page
    ├── login.html          # Cookie demo - login
    ├── welcome_back.html   # Cookie demo - logged in
    ├── guestbook.html      # Full guestbook application
    ├── inspect.html        # Request inspector
    ├── error_demo.html     # Status code demo page
    ├── 404.html            # Custom 404 page
    └── 500.html            # Custom 500 page
```

---

## 🎓 Connecting to Lecture 1

Remember the OSI model from Lecture 1? Here's how it applies:

| Layer | What You're Seeing |
|-------|-------------------|
| **Layer 7: Application** | HTTP requests, HTML, JSON |
| **Layer 4: Transport** | TCP handshake in Wireshark, port 5000 |
| **Layer 3: Network** | IP addresses (127.0.0.1 for localhost) |
| **Layer 2: Data Link** | Loopback interface |
| **Layer 1: Physical** | Your computer's memory (not actual cables) |

When you visit a real website:
1. **DNS** translates the domain to an IP (Lecture 1, Slide 5)
2. **TCP** establishes a connection (3-way handshake)
3. **HTTP** request is sent (what we're seeing today)
4. **Server** processes and responds
5. **Browser** renders the response

---

## 💡 Optional Challenges

### Challenge 1: Add a Feature
Try modifying `demo_app.py` to add:
- A page counter (how many pages viewed this session)
- A "favorite color" preference stored in a cookie
- A second page on the guestbook

### Challenge 2: Inspect Everything
Using Wireshark, capture and screenshot:
1. The TCP three-way handshake
2. An HTTP GET request
3. An HTTP POST request with form data
4. A `Set-Cookie` header

### Challenge 3: Security Exploration
- Try manually editing cookies in DevTools
- What happens if you change the `username` cookie?
- What happens if you delete all cookies?
- Can you see passwords in Wireshark? (Hint: Yes, if transmitted over HTTP!)

### Challenge 4: API Client
Use `curl` from the command line:
```bash
# Simple GET
curl http://localhost:5000/hello

# Verbose (show headers)
curl -v http://localhost:5000/hello

# POST with form data
curl -X POST -d "name=Alice&color=blue" http://localhost:5000/greet

# GET JSON API
curl http://localhost:5000/api/status

# POST JSON to API
curl -X POST -H "Content-Type: application/json" \
  -d '{"message":"Hello from curl"}' \
  http://localhost:5000/api/echo
```

---

## 🐛 Troubleshooting

### "Address already in use"
Another process is using port 5000. Either:
- Stop that process
- Change the port in `demo_app.py` (line at bottom: `app.run(port=5000)`)

### "ModuleNotFoundError: No module named 'flask'"
Install Flask:
```bash
pip install Flask
```

### Can't see cookies in DevTools
Make sure you're looking at the right domain (`localhost:5000`) in Application → Cookies.

### Wireshark shows no traffic
Make sure you're:
1. Capturing on the **Loopback** interface
2. Using the filter `tcp.port == 5000`
3. Actually making requests in your browser

---

## 📖 Additional Resources

### Official Documentation
- **Flask:** https://flask.palletsprojects.com/
- **HTTP Protocol:** https://developer.mozilla.org/en-US/docs/Web/HTTP
- **Wireshark:** https://www.wireshark.org/docs/

### Learning Tools
- **Chrome DevTools:** https://developer.chrome.com/docs/devtools/
- **HTTP Status Codes:** https://http.cat/ (fun!)
- **HTTP Headers:** https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers

### Next Steps
- Learn about HTTPS/TLS (encrypted HTTP)
- Explore databases (SQLite, PostgreSQL)
- Learn JavaScript for frontend interactivity
- Deploy to the real internet (Heroku, AWS, DigitalOcean)

---

## 📝 Notes for Students

### This is a Learning Demo
- The guestbook stores messages in memory (they disappear when you restart)
- There's no authentication (anyone can be any username)
- Cookies are not encrypted or secured
- **This is intentional!** It makes learning easier.

### Production Differences
Real applications would use:
- **HTTPS** instead of HTTP
- **Sessions** with secure, encrypted session IDs
- **Databases** instead of in-memory storage
- **Password hashing** (never store plain text passwords)
- **CSRF protection** for forms
- **Input validation** and sanitization

### The Most Important Lesson
The web isn't magic. It's just:
1. Text being sent over TCP/IP
2. Servers processing requests
3. HTML being rendered in browsers

You can build this. You can understand this. You can inspect this.

---

## 🎬 Lecture Flow Suggestion

1. **Start with Python's http.server** (2 min)
   - Show the limitation
   - Transition: "We need logic!"

2. **Hello World Flask** (5 min)
   - Simplest route
   - Inspect in DevTools

3. **Dynamic Content** (5 min)
   - Templates and variables
   - View source vs. rendered HTML

4. **Forms and POST** (8 min)
   - Show form submission
   - Inspect form data in Network tab

5. **Cookies** (8 min)
   - Login demo
   - Inspect in Application tab
   - Show cookies in Network headers

6. **Wireshark Deep Dive** (15 min)
   - TCP handshake
   - HTTP requests in plaintext
   - Form data visible
   - Cookie headers
   - **Why HTTPS matters**

7. **Guestbook** (5 min)
   - Everything together
   - Real application feel

8. **Wrap-up** (5 min)
   - Connect to OSI model
   - Security implications
   - Real-world differences

**Total: ~50 minutes of demos**

---

## 🤝 Contributing

This is a teaching resource. If you find bugs or have suggestions:
1. Fix them yourself (great learning!)
2. Share with your instructor
3. Help your classmates

---

## 📄 License

This is educational material. Use it, modify it, share it, learn from it!

---

## 🙏 Acknowledgments

Built for **Internet Week** - Introduction to Computer Science course.

**Learning Objectives:**
- Understand HTTP protocol
- Inspect network traffic
- Build a simple web application
- Connect theory (Lecture 1) to practice (Lecture 2)

**Remember:** Every website you visit follows these same patterns. Now you know how it works! 🎉
