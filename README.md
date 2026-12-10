# Justlife portal sync

Every 10 minutes, the workflow in `.github/workflows/justlife-portal-sync.yml` asks the Justlife x Wisewell
Partnership Dashboard to check Justlife's partner portal (partner.justlife.com) for new requests. The dashboard
adds each new request to its Requests tab and posts it in #justlife-wisewell on Slack.

- Nothing sensitive lives here: no customer data, no portal login, no stored key. The portal login is kept on Vercel.
  The job proves it is this workflow with a short-lived token signed by GitHub, which the dashboard verifies.
- The run log shows counts only.
- A weekly keep-alive stops GitHub from pausing the schedule after 60 days without commits.
- To run it now: Actions → Justlife portal sync → Run workflow.
