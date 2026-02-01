# 🦈 Wireshark Tutorial for Lecture 2

## What is Wireshark?

Wireshark is a **network protocol analyzer** - essentially a "wiretap" for your network traffic. It lets you see the actual packets being sent between your computer and servers.

Unlike DevTools (which shows you what the browser thinks happened), Wireshark shows you what **actually happened on the wire**.

---

## Installation

### macOS:
```bash
brew install --cask wireshark
```
Or download from: https://www.wireshark.org/download.html

### Linux:
```bash
sudo apt-get install wireshark
```

### Windows:
Download from: https://www.wireshark.org/download.html

---

## Setup for This Demo

### Step 1: Start the Flask Server
```bash
python demo_app.py
```
Server should be running on `http://localhost:5000`

### Step 2: Open Wireshark
Launch Wireshark from your applications.

### Step 3: Select the Loopback Interface
- Look for an interface named:
  - **macOS/Linux:** `lo0` or `Loopback: lo0`
  - **Windows:** `Loopback` or `Adapter for loopback traffic capture`
- Double-click it to start capturing

### Step 4: Apply a Filter
In the filter bar at the top, type:
```
tcp.port == 5000
```
Press Enter. Now you'll only see traffic to/from port 5000.

---

## What You'll See: The Demos

### Demo 1: TCP Three-Way Handshake

**Action:** Visit `http://localhost:5000` in your browser

**What to Look For in Wireshark:**

1. **SYN packet** (Client → Server)
   - Your browser initiating connection
   - Flags: `[SYN]`
   - Info: `... → 5000 [SYN]`

2. **SYN-ACK packet** (Server → Client)
   - Server acknowledging and responding
   - Flags: `[SYN, ACK]`
   - Info: `5000 → ... [SYN, ACK]`

3. **ACK packet** (Client → Server)
   - Client acknowledging
   - Flags: `[ACK]`
   - Info: `... → 5000 [ACK]`

**This is Layer 4 (Transport Layer) from the OSI model!**

### Demo 2: HTTP GET Request

**Action:** Click around the Flask demo (any page)

**What to Look For:**

1. Find a packet with `[PSH, ACK]` flags and `HTTP` in the Protocol column
2. Click it
3. Look at the bottom panels:

**Packet Details (Middle Panel):**
- Expand `Hypertext Transfer Protocol`
- See the full HTTP request:
  ```
  GET / HTTP/1.1
  Host: localhost:5000
  User-Agent: Mozilla/5.0 (...)
  Accept: text/html,application/xhtml+xml
  Accept-Language: en-US,en;q=0.9
  Accept-Encoding: gzip, deflate
  Connection: keep-alive
  ```

**Packet Bytes (Bottom Panel):**
- Shows the raw bytes
- You can see the ASCII text on the right!

**Pro Tip:** Right-click the packet → **Follow → HTTP Stream**
- This shows the ENTIRE conversation (request + response) in a readable format!

### Demo 3: HTTP POST with Form Data

**Action:** Go to `/form-demo` and submit the form

**What to Look For:**

1. Find the POST packet (Protocol: HTTP, Info: `POST /greet`)
2. Right-click → Follow → HTTP Stream
3. **Look at the request:**
   ```
   POST /greet HTTP/1.1
   Host: localhost:5000
   Content-Type: application/x-www-form-urlencoded
   Content-Length: 25
   
   name=Alice&color=blue
   ```

**Key Observation:** The form data is in **plain text**! Anyone capturing packets can read it.

**This is why HTTPS is critical for passwords and sensitive data!**

### Demo 4: Cookies in Action

**Action:** 
1. Go to `/cookie-demo`
2. Log in with a username
3. Refresh the page

**What to Look For:**

**First request (login):**
```
POST /login HTTP/1.1
Host: localhost:5000
Content-Type: application/x-www-form-urlencoded

username=Alice
```

**Response with Set-Cookie:**
```
HTTP/1.1 302 FOUND
Set-Cookie: username=Alice; Path=/; Max-Age=3600
Set-Cookie: visit_count=1; Path=/; Max-Age=3600
Location: /cookie-demo
```

**Subsequent requests:**
```
GET /cookie-demo HTTP/1.1
Host: localhost:5000
Cookie: username=Alice; visit_count=1
```

**Notice:** The browser automatically sends the cookie with every request!

### Demo 5: JSON API

**Action:** Visit `/api/status`

**What to Look For:**

**Response has different Content-Type:**
```
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 98

{"status":"online","timestamp":"2026-02-01T...","visitor_count":0,"message_count":0}
```

**This is a RESTful API response!**

---

## Wireshark Features You'll Use

### Display Filters
- `tcp.port == 5000` - Only port 5000
- `http` - Only HTTP traffic
- `http.request.method == "POST"` - Only POST requests
- `http.cookie` - Only requests with cookies
- `http.set_cookie` - Only responses setting cookies

### Follow Stream
- Right-click any packet → **Follow → HTTP Stream**
- Shows the full conversation in a readable format
- Color-coded: red = client to server, blue = server to client

### Export Objects
- File → Export Objects → HTTP
- Extract files transferred over HTTP

### Statistics
- Statistics → Conversations
- See all connections between hosts

---

## Key Observations

### 1. Everything is Plaintext
- HTTP sends everything unencrypted
- Anyone on the network can read it
- Usernames, passwords, form data - all visible

### 2. TCP is Reliable
- Every packet is acknowledged
- Retransmissions if packets are lost
- Sequence numbers ensure correct order

### 3. HTTP is Text-Based
- Headers are human-readable ASCII
- Makes debugging easier
- But also makes it less efficient than binary protocols

### 4. The Browser Does a LOT
- Multiple TCP connections
- Parallel requests for resources
- Automatic cookie management
- Connection reuse (keep-alive)

---

## Try This: HTTPS Comparison

### HTTP (What We've Been Doing):
1. Visit `http://localhost:5000`
2. Capture in Wireshark
3. **You can read everything**

### HTTPS (Real Website):
1. Visit `https://example.com`
2. Capture in Wireshark
3. Filter: `tcp.port == 443`
4. **Everything is encrypted!**

**What You'll See:**
- TLS Handshake (establishing encryption)
- Application Data (encrypted HTTP)
- You can see that communication is happening
- But you **cannot read the content**

This is why HTTPS is essential for security!

---

## Common Issues & Solutions

### "No interfaces found"
- On Linux, run: `sudo wireshark`
- Or add your user to the wireshark group

### "Too much noise"
- Use more specific filters
- Stop other network-heavy applications

### "Can't see localhost traffic"
- Make sure you're capturing on **Loopback** interface
- Not the Wi-Fi or Ethernet interface

### Packets appearing too fast
- Click the capture button to stop
- Then analyze at your own pace
- Use filters to reduce clutter

---

## Assignment: Capture and Explain

Try to capture and screenshot:

1. **TCP Handshake** - Three packets: SYN, SYN-ACK, ACK
2. **HTTP GET Request** - Show the request headers
3. **HTTP POST with Form Data** - Show the form data in the body
4. **Cookie Set** - Show the Set-Cookie header
5. **Cookie Sent** - Show the Cookie header in subsequent request

For each screenshot, write 2-3 sentences explaining what you're seeing.

---

## Going Deeper (Optional)

### Analyze a Full Connection
1. Find the first SYN packet
2. Right-click → Follow → TCP Stream
3. See the entire conversation from handshake to close

### Timing Analysis
1. Select a packet
2. Right-click → Protocol Preferences → Time Format → Seconds Since Previous Displayed Packet
3. See how long between packets

### Packet Size Analysis
1. Statistics → Packet Lengths
2. See distribution of packet sizes

---

## Remember

### Wireshark Shows Reality
- DevTools shows what the browser **thinks** happened
- Wireshark shows what **actually** happened on the network

### Ethical Use Only
- Only capture YOUR OWN traffic
- Don't snoop on others
- Even on shared networks (café, school), respect privacy

### The Power of Understanding
- Understanding network traffic makes you a better developer
- Debugging becomes easier
- Security awareness increases
- You're not guessing - you're observing!

---

## Resources

- **Official Wireshark Docs:** https://www.wireshark.org/docs/
- **Display Filter Reference:** https://www.wireshark.org/docs/dfref/
- **Sample Captures:** https://wiki.wireshark.org/SampleCaptures
- **Wireshark University:** https://www.wireshark.org/#learnWS

---

## Quick Reference Card

| Task | How To |
|------|--------|
| Start capture | Double-click interface |
| Stop capture | Click red square button |
| Apply filter | Type in filter bar, press Enter |
| Follow stream | Right-click packet → Follow → HTTP/TCP Stream |
| Clear capture | Edit → Clear (or Ctrl+Shift+K) |
| Find packet | Ctrl+F (or Edit → Find Packet) |
| Export HTTP | File → Export Objects → HTTP |

---

Now go capture some packets! 🦈
