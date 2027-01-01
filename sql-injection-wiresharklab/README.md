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

<img width="237" height="85" alt="Screenshot 2026-12-31 233021" src="https://github.com/user-attachments/assets/0c5a4b09-5bcb-495a-acad-6c8352f2840f" />


**A single quote (`1'`)** throws a database error. That's the tell: my input is
reaching the database unchecked, so the page is vulnerable.

<img width="466" height="17" alt="Screenshot 2026-12-31 233029" src="https://github.com/user-attachments/assets/13bf4006-3509-4517-910b-990568b95403" />


**The attack (`1' OR '1'='1`)** returns the entire user list. The condition is
always true, so the query hands back every row instead of one.

<img width="203" height="204" alt="Screenshot 2026-12-31 233035" src="https://github.com/user-attachments/assets/9b9a1193-a26a-4f20-9e3f-964acbe9ab35" />


## Phase 2 — Finding the attack as a defender

Pulling off the attack is only half of it. The real skill is spotting it in the
traffic, so I switched to Wireshark and read the capture.

The filter `http.request.uri contains "sqli"` pulls out only the requests to the
vulnerable page, so I'm not digging through hundreds of packets.

<img width="470" height="150" alt="Screenshot 2026-12-31 233136" src="https://github.com/user-attachments/assets/5e670486-aa62-455b-8e77-433ebcb8ad7e" />


I right-clicked the **last** request (I ran the inputs in order, so the last one
is the attack) and chose **Follow → HTTP Stream**. A single packet only shows
one side and is split up and hard to read. Following the stream stitches the
whole exchange into one window: the **red** is the request my browser sent, where
`%27` is the encoded single quote that proves the injection, and the **blue** is
the server's response with the user data.

<img width="289" height="260" alt="Screenshot 2026-12-31 233142" src="https://github.com/user-attachments/assets/8f0ff8fb-5c49-4db9-92a2-a745fc35152f" />

## Phase 3 — Confirming the fix

I switched DVWA to the **Impossible** security level and ran the exact same
attack. This time it comes back **empty** — no names in the HTML. That's what a
properly secured page should do: the injection doesn't run, so no data leaks.
("Impossible" doesn't mean literally unbreakable; it means the code is written
to stop the attack.)

<img width="246" height="125" alt="Screenshot 2026-12-31 233152" src="https://github.com/user-attachments/assets/3dc90afb-f388-458d-a507-5172ecbc04ab" />


The URL still shows I ran the attack ('%27' response in the URL), and the bottom confirms the security level
is Impossible.

<img width="298" height="272" alt="Screenshot 2026-12-31 233202" src="https://github.com/user-attachments/assets/39fab29b-34f5-41d9-a855-0f5ff66fba4e" />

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
