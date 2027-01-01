# SQL Injection Detected in Wireshark

A hands-on lab where I exploit a SQL injection vulnerability, capture it in
network traffic, and confirm the fix. I ran DVWA in a Docker container on my
own machine, set to the **Low** security level to start.

**Skills:** SQL injection, Wireshark (PCAP analysis), prepared statements
**Tools:** DVWA, Docker, Wireshark, MariaDB

---

## Phase 1 — Setup and the attack

I started Wireshark on the **loopback adapter** (the attack traffic stays on my
own machine at `127.0.0.1`, so that's where it shows up), then went to the SQL
Injection page and ran three inputs one at a time.

**Normal input (`1`)** returns a single user, which is how the page is supposed
to behave.

![Normal result](screenshots/01-normal.png)

**A single quote (`1'`)** throws a database error. That's the tell: my input is
reaching the database unchecked, so the page is vulnerable.

![SQL error](screenshots/02-error.png)

**The attack (`1' OR '1'='1`)** returns the entire user list. The condition is
always true, so the query hands back every row instead of one.

![Attack result — full user list](screenshots/03-attack.png)

## Phase 2 — Finding the attack as a defender

Pulling off the attack is only half of it. The real skill is spotting it in the
traffic, so I switched to Wireshark and read the capture.

The filter `http.request.uri contains "sqli"` pulls out only the requests to the
vulnerable page, so I'm not digging through hundreds of packets.

![Filtered packet list](screenshots/04-wireshark-list.png)

I right-clicked the **last** request (I ran the inputs in order, so the last one
is the attack) and chose **Follow → HTTP Stream**. A single packet only shows
one side and is split up and hard to read. Following the stream stitches the
whole exchange into one window: the **red** is the request my browser sent, where
`%27` is the encoded single quote that proves the injection, and the **blue** is
the server's response with the user data.

![HTTP stream — request and response](screenshots/05-wireshark-stream.png)

## Phase 3 — Confirming the fix

I switched DVWA to the **Impossible** security level and ran the exact same
attack. This time it comes back **empty** — no names in the HTML. That's what a
properly secured page should do: the injection doesn't run, so no data leaks.
("Impossible" doesn't mean literally unbreakable; it means the code is written
to stop the attack.)

![Attack fails at Impossible level](screenshots/06-fixed.png)

The URL still shows I ran the attack, and the bottom confirms the security level
is Impossible.

![Proof — URL and security level](screenshots/07-fixed-proof.png)

---

## What I learned

- A single quote is a fast way to test whether a page is vulnerable to SQL
  injection.
- Being able to find the attack in a packet capture matters more than running
  it — that's the defender's side.
- The attack also lands in the web server's access log, so even if HTTPS hid it
  from Wireshark, a defender could still catch it there.
- The Impossible level uses **prepared statements**, which keep user input
  separate from the SQL command so the injection is treated as data, not code.



| Lab | Skills | Status |
| --- | --- | --- |
| [SQL Injection in Wireshark](sql-injection-wiresharklab) | Wireshark, SQL injection, prepared statements | Complete |


---

## Acknowledgments

Steps adapted from a guided walkthrough. I used AI to help plan and format this
lab, and I ran the tests and recorded the results myself.
