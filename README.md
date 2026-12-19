# Cricket mock auction

Live IPL-style mock auction for 2–4 players, in one static page.

- The host opens the page, creates a room and sends the link. Friends open it, enter a name and team, and join. No accounts.
- Players connect peer-to-peer (PeerJS/WebRTC). The auction runs in the host's browser, so the host keeps that tab open. If the host refreshes, the game resumes paused.
- Default pools: the 8 IPL 2026 pools plus the all-Indian bonus pool. The host can edit the list in the lobby.
- Rules the host can change: purse (default ₹100 Cr), bid timer, max squad size, max overseas, bid increment, and whether to shuffle each pool.
