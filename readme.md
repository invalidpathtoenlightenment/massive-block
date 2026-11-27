
# massive-block

Blocks the 389 domains Massive (usemassive.com) sends cold recruiting email from.

## Files

- **massive-block-thunderbird.dat** — Thunderbird filter for Gmail accounts. Marks mail from any of these domains as junk and moves it to Gmail's Spam folder.
- **massive-block-pi-hole.json** — Pi-hole v6 API request that adds every domain (and its subdomains) to the deny list.
- **massive-block.csv** — the plain domain list, one per line, for anything else.

## Thunderbird (Gmail)

1. Replace `your%40email` with your address, keeping `%40` for the `@` (e.g. `jane%40gmail.com`).
2. In Thunderbird, open your profile folder (Help → Troubleshooting Information → Profile Folder → Open Folder), then go into `ImapMail/imap.gmail.com/`.
3. Close Thunderbird, leaving that folder open.
4. If there's no `msgFilterRules.dat`, copy this file there under that name. If there is one, paste in everything from this file except the first two lines (`version=` and `logging=`) at the end of it.
5. Start Thunderbird. The filter shows under Tools → Message Filters.

## Pi-hole

Using the API:
```
SID=$(curl -s -X POST http://pi.hole/api/auth -d '{"password":"YOUR_PASSWORD"}' | jq -r .session.sid)
curl -s -X POST http://pi.hole/api/domains/deny/regex -H "X-FTL-SID: $SID" -H "Content-Type: application/json" --data @massive-block-pi-hole.json
```
Or on the Pi-hole itself:
```
sudo pihole --wild $(tail -n +2 massive-block.csv)
```
Pi-hole blocks links and sites on these domains. It doesn't stop the email from arriving.
