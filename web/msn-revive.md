# MSN Revive

**Category:** Web | **Difficulty:** Medium | **Flag:** `srdnlen{n0st4lg14_1s_4_vuln3r4b1l1ty_t00}`

## Overview
A nostalgic MSN Messenger clone with a Node.js gateway proxy and Flask backend, where a Content-Length desync vulnerability enables HTTP request smuggling to access a localhost-only endpoint containing the flag.

## Solution

The architecture is: **nginx** -> **gateway (Node.js/Express)** -> **backend (Flask)**

The flag is stored in a chat message between two pre-seeded users (`justlel` and `darkknight`) in session `00000000-0000-0000-0000-000000000000`. The only way to read it is via `/api/export/chat`, which is restricted to localhost access by the gateway.

### The Vulnerability: HTTP Request Smuggling via Content-Length Desync

In `gateway.js`, when handling `POST /api/chat/event` with `Content-Type: application/x-msnmsgrp2p`, the gateway does something dangerous:

1. It collects the **entire request body** from the client
2. It reads a `totalSize` field from the P2P binary header (uint64 LE at offset 16)
3. It sets `Content-Length = totalSize + 48` when proxying to the backend
4. It sends the **entire body** (not truncated) to the backend

This creates a CL desync: the backend reads only `Content-Length` bytes but receives more data. The extra bytes remain buffered on the keep-alive connection between gateway and backend, and are interpreted as a **new HTTP request** — one that originates from the gateway (localhost).

### Exploit Steps

1. **Register & login** — create a regular user account
2. **Create a chat session** with an existing user (e.g., `justlel`) to get a valid session ID
3. **Craft a P2P emoticon payload** with:
   - A valid P2P binary structure (headers + SLP invite + image data) that the parser accepts
   - A `totalSize` field sized so that `totalSize + 48` equals exactly the legitimate payload size
   - **Appended after the legitimate payload**: a full HTTP request to `POST /api/export/chat` targeting the flag session
4. **Send the payload** — the gateway forwards it all but tells the backend the body is smaller
5. **Send a follow-up request** — the backend processes the smuggled export request first, returning the flag in the response

The key insight is that the gateway's `httpAgent` uses `keepAlive: true`, so the same TCP connection is reused between gateway and backend. The smuggled bytes persist on the connection and get processed as the next request.

### Key Code (gateway.js lines 171-188)
```javascript
app.post("/api/chat/event", (req, res) => {
  proxyRequest(req, res, {
    modifyHeaders: (headers, body) => {
      if (contentType === "application/x-msnmsgrp2p") {
        const msnSize = extractMsnTotalSize(body); // reads from binary header
        return { ...headers, "content-length": msnSize ?? body.length };
      }
    },
  });
});
```

Reference `solve.py` for the full exploit code.

## Key Takeaways
- HTTP request smuggling via Content-Length desync between a proxy and backend is a classic but powerful technique
- When a proxy modifies Content-Length based on application-layer data but forwards the full body, it creates a smuggling opportunity
- Keep-alive connections between proxy layers are what make smuggling possible — the leftover bytes persist
- Always validate that Content-Length matches the actual body size being forwarded
