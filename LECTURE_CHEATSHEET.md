# 🎓 Lecture 2 Instructor Cheat Sheet

## Pre-Lecture Setup (10 minutes before class)

### Terminal 1: Static Server
```bash
cd [demo_directory]
python3 -m http.server 8000
```
Open: http://localhost:8000/static_demo.html

### Terminal 2: Flask Server
```bash
cd [demo_directory]
python demo_app.py
```
Open: http://localhost:5000

### Browser Setup
- Open Chrome/Firefox
- Open DevTools (F12)
- Position: Network tab visible
- Check "Preserve log"
- Second browser window: Application tab visible

### Wireshark Setup
- Open Wireshark
- Select Loopback interface
- Apply filter: `tcp.port == 5000`
- Start capture
- Position window visible to class

---

## Lecture Flow (50 minutes)

### [2 min] Opening
- "Last time: how the Internet works (theory)"
- "Today: how the Web works (practice)"
- "We're going to BUILD something and INSPECT it"

### [2 min] Demo 0: Python http.server
**Script:**
- "Simplest way to serve web pages"
- `python3 -m http.server 8000`
- Visit http://localhost:8000/static_demo.html
- **DevTools:** Show simple GET request
- **Problem:** "Can only serve files. No logic. No dynamic content."
- **Transition:** "That's why we need Flask"

### [5 min] Demo 1: Hello World Flask
**Script:**
- Show `demo_app.py` - just 6 lines!
- Start server: `python demo_app.py`
- Visit: http://localhost:5000/hello
- **DevTools → Network:** 
  - Click the request
  - Headers tab: show GET, 200 OK
  - Response tab: show "Hello, Internet!"
- **Key Point:** "Server is RUNNING CODE to generate this"

### [5 min] Demo 2: Dynamic Content
**Script:**
- Visit: http://localhost:5000/dynamic
- **Show:** Current time changes
- **Code:** Open `templates/dynamic.html`
- **Point out:** `{{ time }}` template variable
- **DevTools:** View Page Source - no template syntax!
- **Key Point:** "Server renders template, sends HTML"

### [8 min] Demo 3: Forms & POST
**Script:**
- Visit: http://localhost:5000/form-demo
- **Before submitting:** "Watch the Network tab"
- Fill form: name="Alice", color="blue"
- Submit
- **DevTools → Network:**
  - Find POST request to `/greet`
  - Headers: Method is POST
  - **Payload tab:** Show form data
- **Key Point:** "POST sends data in the body, not the URL"

### [8 min] Demo 4: Cookies
**Script:**
- Visit: http://localhost:5000/cookie-demo
- Shows login page (no cookie yet)
- **Before login:** "Open Application tab"
- Application → Cookies → localhost:5000
- Login with username="Bob"
- **DevTools → Network:**
  - Find POST to `/login`
  - Response Headers: **Show Set-Cookie header**
- **Application tab:** Cookie appears!
- Refresh page - "Welcome back, Bob!"
- **Network tab:** Cookie header in request
- **Key Point:** "Cookies create memory in stateless HTTP"

### [15 min] WIRESHARK DEEP DIVE ⭐

**Demo 5: TCP Handshake**
- Clear Wireshark capture
- Start fresh capture
- Visit: http://localhost:5000
- **Stop capture**
- **Find the three packets:**
  1. SYN (your browser)
  2. SYN-ACK (server)
  3. ACK (your browser)
- **Script:** "This is Layer 4 - Transport Layer. Before HTTP can happen, TCP must connect."

**Demo 6: HTTP Request in Plaintext**
- Find an HTTP packet (PSH, ACK)
- Right-click → Follow → HTTP Stream
- **Show entire conversation:**
```
GET / HTTP/1.1
Host: localhost:5000
...

HTTP/1.1 200 OK
Content-Type: text/html
...
<!DOCTYPE html>
```
- **Key Point:** "Everything is READABLE. This is why HTTPS matters."

**Demo 7: Form Data Visible**
- Go to http://localhost:5000/form-demo
- Submit: name="Secret", color="red"
- **Wireshark:** Find POST packet
- Follow → HTTP Stream
- **Show:** 
```
POST /greet HTTP/1.1
...
name=Secret&color=red
```
- **Script:** "Anyone on the network can see this. Never send passwords over HTTP!"

**Demo 8: Cookies in Headers**
- Visit http://localhost:5000/cookie-demo
- **Wireshark:** Find GET request
- **Show Cookie header:**
```
Cookie: username=Bob; visit_count=2
```
- **Show Set-Cookie in response:**
```
Set-Cookie: visit_count=3; Path=/
```
- **Key Point:** "Browser automatically sends cookies. Server can update them."

**Demo 9: HTTPS Comparison (if time)**
- Visit https://example.com
- **Wireshark:** Filter `tcp.port == 443`
- **Show:** Encrypted gobbledygook
- **Script:** "This is TLS encryption. Can't read the content. This is good!"

### [5 min] Demo 10: Guestbook
**Script:**
- "Let's put it all together"
- Visit: http://localhost:5000/guestbook
- Sign guestbook
- **Point out:**
  - GET request loads page
  - Reads username from cookie
  - POST request saves message
  - Redirect back to GET
  - Server stores messages
- **Key Point:** "This is a real application. Forms + cookies + state."

### [5 min] Wrap-Up
**Connect to Lecture 1:**
- "Remember the OSI model?"
  - Layer 7: HTTP (what we saw today)
  - Layer 4: TCP handshake (we saw in Wireshark)
  - Layer 3: IP addresses (127.0.0.1)
- "Real Internet: packets travel through routers, ISPs, BGP..."
- "Today: all stayed on your computer"

**Security Takeaway:**
- "HTTP is plaintext - use HTTPS"
- "Cookies are not encrypted - mark them Secure"
- "Never trust client data - validate on server"

**What's Next:**
- "Add databases"
- "Add JavaScript"
- "Deploy to real internet"
- "Learn HTTPS/TLS"

---

## Key Talking Points

### Why Flask?
- Minimal - see all the pieces
- Industry-used (Pinterest, LinkedIn)
- Great for learning

### Why Wireshark?
- Shows reality, not abstraction
- Essential debugging tool
- Security awareness

### Why This Matters
- Web isn't magic - it's protocols you can master
- Understanding traffic = understanding vulnerabilities
- Building > consuming

---

## Backup Demos (If Extra Time)

### curl Commands
```bash
# Simple GET
curl http://localhost:5000/hello

# Verbose
curl -v http://localhost:5000/hello

# POST
curl -X POST -d "name=Alice&color=blue" http://localhost:5000/greet

# With cookie
curl -b "username=Alice" http://localhost:5000/cookie-demo
```

### Request Inspector
- Visit: http://localhost:5000/inspect
- Shows all headers browser sent
- "This is sent with EVERY request"

### Status Codes
- Visit: http://localhost:5000/error-demo
- Trigger 404
- Trigger 500
- Show in Network tab

---

## Common Student Questions

**Q: "Is this how real websites work?"**
A: "Yes! Same concepts. They add: databases, caching, load balancers, CDNs. But core is the same."

**Q: "Why not just use JavaScript?"**
A: "Need server for: authentication, database, business logic, secrets. Can't trust client."

**Q: "Is Flask slow?"**
A: "Fast enough for most use cases. Instagram uses it. But there are faster options (Go, Rust)."

**Q: "How do I learn more?"**
A: "Build something! Personal website, blog, API. Code is in the repo."

---

## Troubleshooting

### Port already in use
```bash
lsof -ti:5000 | xargs kill -9
```

### Wireshark showing nothing
- Wrong interface? Use Loopback
- Wrong filter? Use `tcp.port == 5000`
- Not capturing? Click shark fin icon

### DevTools not showing request
- Did you check "Preserve log"?
- Did the page redirect too fast?
- Try Network → All (not just XHR)

---

## Post-Lecture

### Share with Students
- Complete repo with code
- README with setup instructions
- Wireshark guide
- Encourage them to modify and experiment

### Assignment Ideas
1. Add a feature to the guestbook
2. Capture and label 5 Wireshark screenshots
3. Build their own Flask app
4. Security audit: find vulnerabilities

---

## Timing Allocation

| Section | Time | Critical? |
|---------|------|-----------|
| Intro + http.server | 4 min | Yes |
| Hello World Flask | 5 min | Yes |
| Dynamic content | 5 min | Yes |
| Forms & POST | 8 min | **YES** |
| Cookies | 8 min | **YES** |
| **Wireshark** | 15 min | **CRITICAL** |
| Guestbook | 5 min | Optional |
| Wrap-up | 5 min | Yes |

**If running short on time:** Skip guestbook, keep Wireshark.

**If have extra time:** Request inspector, status codes, curl demos.

---

## Success Metrics

Students should leave knowing:
- ✅ HTTP is text over TCP/IP
- ✅ GET vs POST
- ✅ What cookies are and how they work
- ✅ How to inspect traffic (DevTools & Wireshark)
- ✅ Why HTTPS matters
- ✅ They can build web apps

---

Good luck! 🎓
