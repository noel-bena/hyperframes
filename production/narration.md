# BEYOND THE CLICK — Narration Script

**Target runtime:** 112 seconds  
**Delivery:** Calm, assured, curious; premium technology documentary  
**Language:** English  
**Suggested TTS starting point:** af_nova or am_adam, speed around 0.9–1.0. Record/generate and time the actual read before locking captions.

## Full narration

### 01 — THE CLICK (00:00–00:08)
One click. A page appears. But between those two moments, an invisible system wakes up.

### 02 — INSIDE THE BROWSER (00:08–00:18)
Your browser reads the address, checks what it already knows, and prepares a request for the right destination.

### 03 — DNS RESOLUTION (00:18–00:29)
A resolver looks up the domain and finds the server's IP address. A cached answer can make this step nearly invisible.

### 04 — THE SECURE CONNECTION (00:29–00:41)
The browser establishes a connection. With HTTPS, it verifies the server and negotiates encryption before the request moves on.

### 05 — THE EDGE NETWORK (00:41–00:53)
At the network edge, a nearby cache may already have what you need. If it does, the response can begin without waking the application.

### 06 — THE APPLICATION SERVER (00:53–01:07)
Otherwise, a gateway routes the request to an application server. It checks identity, applies the product's rules, and decides what information is needed.

### 07 — THE DATABASE (01:07–01:21)
That may mean asking a database. A query uses indexes to find matching records, reads the data, and returns the result to the application.

### 08 — THE RESPONSE (01:21–01:34)
The server shapes the result into a response: a status code, headers, and often a payload such as JSON. The bytes travel back through the network.

### 09 — THE BROWSER RENDERS (01:34–01:45)
Your browser receives the response, builds the document and style models, runs the necessary JavaScript, then lays out, paints, and composites the pixels.

### 10 — EVERYTHING CONNECTED (01:45–01:52)
And there it is. A world of coordinated systems, hidden behind one click.

---

## Recording and timing notes

- The timecodes are editorial targets, not final word-level caption timestamps.
- The script is intentionally concise. The read should feel measured, not rushed.
- Generate or record the narration before final caption timing. Use the resulting audio as the timing source, then transcribe it to word-level timestamps.
- If a scene's spoken line runs long, adjust the visual hold or transition before speeding up the voice.
- Do not stretch or time-warp narration unnaturally to hit the storyboard.
- Keep a short breath between major chapters where possible.

## Technical accuracy notes

- DNS may be satisfied by browser, operating-system, resolver, or other caches; a fresh lookup is not guaranteed on every navigation.
- A browser may reuse an existing connection. HTTPS security uses TLS; HTTP/3 uses QUIC as its transport. The visuals should communicate secure setup without asserting one transport for every request.
- A CDN/cache can serve content without an origin application request. Cache behavior depends on the resource and configuration.
- Application servers do not always query a database; the film says "may" to preserve this distinction.
- The browser rendering pipeline is simplified for storytelling. DOM/CSSOM construction, JavaScript execution, style calculation, layout, paint, and compositing can overlap or be interleaved; do not depict them as a universal rigid sequence.
- Use fictional example domains, addresses, payloads, and telemetry. Do not imply the shown values are a real live trace.
