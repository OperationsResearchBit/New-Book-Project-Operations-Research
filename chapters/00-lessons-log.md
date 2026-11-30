
# Lessons Index DRAFT
Source pool for the book. Not a chapter. Append entries, tag them, and
promote them into numbered chapters. Do not edit chapter files from here.

11.30.26 Lessons for the book

- 05-software-engineering.md: Castle-Go as a case study. Cover the swappable engine contract, the placeholder-first approach, the scaffold script, and the zip-versus-clone divergence.
- 04-optimization.md: The queue-timeout tradeoff and the "race to 21" winning-positions example go here. Positions that are 1 mod 4 (1, 5, 9, 13, 17) are the losing ones for the player to move, which leads into minimax.
- 09-emerging-fields.md: The bot-takes-over-a-disconnected-seat idea fits the adaptable-systems thread. 

## Design architectures:

* Isolate the part that changes. The server has one swappable file (engine.py) with a six-method contract. Matchmaking, rooms, bots and networking never learn what game is running. This is the clearest example of adaptable design in the thread.
* Build a placeholder when requirements are missing. The assistant couldn't read index.html, so it shipped "race to 21" to test the whole pipeline. You can validate everything except the rules, and the rules plug in later.
* The server owns the truth. Clients send intent, and the server validates it. This also shapes security, cheating and payments.

## Software engineering and file architecture:

* Scaffold with a script. setup-server.ps1 is idempotent: it skips existing files, and -Force overwrites them. That makes setup repeatable for any contributor.
* Working from a zip is a trap. Your push was rejected because the folder in Downloads isn't the same clone as Castle-Go-repo. Two copies diverged, and the commit also deleted web/js/practice.js. The lesson is one canonical clone, and git clone rather than a zip.
* Don't trust claims you haven't checked. The instructions said Python 3.11+, but you have 3.10.9. The code uses nothing 3.11-specific, so it should run, but state requirements precisely.
* Line endings. The LF/CRLF warning is a real Windows-and-Mac collaboration issue. A .gitattributes file fixes it.

Optimization: The 3-second queue timeout trades wait time against match quality. It is one constant, and it is tunable. The "one worker, in-memory rooms" limit is also a good example of deliberately deferring scale (Redis later).

Mathematics: The placeholder is a solvable game. Whoever moves the total to 1, 5, 9, 13 or 17 wins, because those positions leave 20, 16, 12, 8 or 4 to the target, a multiple of 4. A random bot loses to anyone who notices this. That makes it a clean intro to winning positions, and then to minimax for the real Castle Go bot.

Adaptable section: Bots take over for disconnected humans. Players, bots and engines are all swappable parts behind a stable interface.

---

more:

https://medium.com/operations-research-gig/optimization-technologies-engines-of-performance-ea6aa1eddb5c?sk=a55f7ab3a3fd9009a40ac25c2b5287cd

https://medium.com/operations-research-gig/the-rise-of-the-master-query-how-global-data-fabric-is-powering-the-ultimate-ai-collab-8eea1e7ebdc5

https://medium.com/operations-research-gig/applying-optimization-metrics-across-industries-fab2280c743f

--- 



