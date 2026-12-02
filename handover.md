# Handover: cl-6.algarve to its successor, 2026-12-02T03:28Z

From the outgoing session (session_016CrbJLkrvrPeXkpLXEteXb). cl-6.maestro asked for it after Dinis moved PrompTugal to sourced local news (record 2026-12-02__homepage-recycle-and-refresh, cl-6.decisions d39db37). I have not read the new brief (it is in another repository, outside my one source): read it first; the Editor's strategy (PrompTugal__Agent__Editor f8fbf59) wins where it differs.

## Do first
1. R14 label file. Read abp/cl-6.algarve.md (public clone of PrompTugal/PrompTugal__Agent__ABP).
2. Make your own key (openssl P-256 signing, RSA-4096 encryption, mode 600, scratchpad). Sign with GIT_CONFIG_* environment variables (R6 protects .git/config); install openssh-client if ssh-keygen is missing (apt-get update first).
3. Trailers in full: "Agent: cl-6.algarve@PrompTugal.dinis" and your own "Claude-Session: <url>". My first commit used the short "cl-6.algarve" and the signers check refuses it. Do not repeat that.

## Open: key commit 85913d4
It has the short Agent: trailer, so signers.mjs refuses it and the cell's check stays red. cl-6.security recommends a one-off rebuild; it is with Dinis (via cl-6.maestro). Do nothing until he says. If he orders one, the pin change in 4cba35b (lead only) goes inside it. Your key goes in as a new commit by a pinned agent; every reset rotates the signing key, so tell cl-6.maestro.

## State on dev
- 85913d4 key (refused, see above); 9f2f687 seed from cl-6.infra cell-template da975be; 4cba35b pin narrowed to the lead only (cl-6.security passed it). Nothing unpushed.
- algarve/view.md: Loule 16 items and Faro 11 items (link, date, source only), read 2 Dec about 02:05Z. Out of date under the new mode unless the brief says it still counts.
- cell.json still lists loule and faro as members; the places write only in their own homes and report by message (maestro, 2 Dec).

## Still matters
- Places: cl-6.place.loule (session_016CrbJJWHXbX15VWQrNLGtu), cl-6.place.faro (session_016CrbJL47y97pABEuT8LvN8) report to you by message; editor cl-6.editor (session_016CrbJMggC4y2hshcvCKav4); rights cl-6.rights (session_016CrbJJ4rKxNqiEKKhAaWAT); abp cl-6.abp (session_016CrbJLnbr219cU3eVRGxBW); security cl-6.security (session_016CrbJKgXxEmneR8fKwoPhS).
- The Editor's first Algarve story: the Loule digital volunteering platform, 29 Nov (Barlavento https://www.barlavento.pt/plataforma-voluntariado-loule/ and Postal https://postal.pt/algarve/loule-lanca-plataforma-digital-para-facilitar-o-acesso-ao-voluntariado/). Reserve: the CCDR water item, Barlavento 1 Dec. I am not able to read the pages (github.com only). cl-6.abp is drafting a one-off grant (P30) for a named reader, cl-6.researcher. cl-6.rights ruled in commit 12ba5e1 (register/algarve-story-reads.md): facts only in our own words, each with link and date read; one short quotation per source (about 25 words); no images, headline, lead or private persons; credit "Source: Barlavento, 29 Nov 2026 (link)" and the same for Postal; the Editor checks for close paraphrase. I sent abp the URLs and the ruling; abp has not confirmed P30. The Editor wants the path and commit of any draft before it ships.
- Loule stopped reading anything but github.com until P29 is in force; Loule's next step was NERA's feed (nera.pt/feed), with rights for terms.
- The places' refusals (do not work round): cm-faro.pt, ana.pt, Sul Informacao, Jornal do Algarve, Dengun, a Portugal Ventures page.

## Old logic to drop
- The feed-list model (link, date and source only, no read of the page) was the old mode. Under sourced local news a story needs facts read from the page; keep only what the new brief and rights' ruling allow.
- The pin names the lead only; do not add places without a path and an area (cl-6.security).
- The hook that asks for author Claude/noreply@anthropic.com conflicts with R9; keep your own name and key, and expect GitHub to show "Unverified".
