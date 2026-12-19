# Cricket mock auction

Live IPL-style mock auction for 2–4 players, in one static page.

- The host opens the page, creates a room and sends the link. Friends open it, enter a name and team, and join. No accounts.
- Players connect peer-to-peer (PeerJS/WebRTC) and, as a fallback for networks that block that, through public MQTT relay servers over secure WebSockets. The auction runs in the host's browser, so the host keeps that tab open and on screen. If the host refreshes, the game resumes paused.
- Every room draws a fresh 72 players (8 pools of 8 by role, plus an all-Indian bonus pool) from the 330+ players in `players.js`: recent seasons (2023–26) or all-time. Players from your last auction come up less often. The original chat list is still available, and the host can edit the draw in the lobby.
- At the end, every team is graded on its best XI (max 4 overseas, a keeper, 5 bowling and 6 batting options) using the player ratings in `players.js`, plus bench depth, and the teams are ranked. A fan vote is still there for arguments.
- Rules the host can change: purse (default ₹100 Cr), bid timer, max squad size, max overseas, bid increment, and whether to shuffle each pool.
