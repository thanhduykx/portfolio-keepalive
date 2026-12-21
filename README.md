# Portfolio health check

Calls `https://anhhoduong.id.vn/health` every 10 minutes from GitHub Actions.
This public repository contains only the health-check schedule, no portfolio source or credentials.

The workflow also supports manual runs and validates the JSON health response.
It uses a standard Ubuntu runner without third-party actions or repository checkout.

GitHub schedules can be delayed or dropped under load. Public repository schedules can be disabled after 60 days without repository activity; re-enable the workflow in Actions when needed. This is a best-effort keepalive, not an uptime guarantee.

Render Free instance hours remain shared across the workspace (750 hours per calendar month).
Disable this workflow from Actions to stop the recurring requests.


<!-- thanhduykx-authorship -->
## Authorship & Copyright

**Thanh Duy-Steve Author** · [@thanhduykx](https://github.com/thanhduykx)

Attribution and copyright information for original contributions is available in [AUTHORSHIP.md](AUTHORSHIP.md).
