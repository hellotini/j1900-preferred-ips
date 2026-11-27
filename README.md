# J1900 preferred entrances

Manual, local-network validation for one existing EdgeTunnel deployment. The scanner stops after a run. Every saved entrance passed six HTTP connection checks and 27 further connection-reuse/Google-page checks at its recorded time.

- [preferred.txt](preferred.txt): `IP:port#remark` for an EdgeTunnel/WorkerVless2sub compatible remote preferred-IP source (`ADDAPI`, if supported by your deployment).
- [endpoints.txt](endpoints.txt): plain `IP:port`.
- [qualified.json](qualified.json), [qualified.csv](qualified.csv): measurements and per-entrance timestamps.
- [metadata.json](metadata.json): run scope and untested inventories.

Keep your own UUID, TLS/WS parameters and exit configuration locally. An entrance IP is not the exit IP Google sees. Measurements describe the user's network at the recorded time; other networks and deployments may differ. Previously saved entrances retain their original timestamps; a later failed measurement removes them. Shared Worker/exit/network failures can affect the whole list.

There are no scheduled Actions or continuously running tests. Publish-only updates do not measure anything. Re-run locally when you want a refreshed batch. Do not publish full proxy configurations or private subscriptions here.
