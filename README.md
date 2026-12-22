# velpay-config

The configuration package of velpay: the connections (merchant accounts of
agents, without secrets) and the profiles (the money rules of one
jurisdiction each). A product mounts it whole into velpay through its slot
`velpay-config` (`contract: ">=1.0,<2"`, `{ dependency: velpay, env:
VELPAY_CONFIG_DIR }`); the instance's passport names the package's version and
the profile's label. Every change is a commit; a release is a tag `vX.Y.Z`
made by the release button alone (Actions, release, Run workflow on `main`,
the version `X.Y.Z`) -- a tag made otherwise turns `tag.yml` red.

| file | what it holds |
| -- | -- |
| `primer-package.yaml` | `schema: 1`, `contract: "1.0"` -- the form of the package |
| `connections.yaml` | `connections: {<id>: {type, enabled, params, health, attempt}}` |
| `profiles/<label>.yaml` | `currency` and `channels` of the profile `<label>` |

The schema of record is velpay's (`backend/app/configuration/schema/`), its
check is velpay's command, the one the machine runs before a deploy:

    python -m app.validate velpay-config <this directory>

Files whose names start with `.` are the repository's and are not read; any
other file in the root but `*.md` is refused. Every field is required, none
has a default. A profile holds the structure of its channels -- id, kind,
direction, connection, method -- never their numbers: the tariff of each
channel (its fee and limits) is the instance's passport's, the parameter
`VELPAY_CHANNEL_TARIFFS`, changed in the Panel (TZ 6.3, 10.4a; velpay v0.10.0,
DM-330). Its form is velpay's (`backend/app/channel_tariffs.py`): a JSON object,
a key per channel id, each `{percent, fixed, min, max}` -- strings, the
amounts in major units of the profile's currency, `max` `""` for no maximum,
a zero fee written explicitly. A channel with no tariff is not offered.

A connection's `health` is `{failures, retry_s}`, both whole and at least 1:
after `failures` errors in a row velpay takes the connection as unhealthy and
hides its channels from the page; every `retry_s` seconds it tries the
connection again, and the first success brings the channels back. This is the
state of the running instance, not a change of the package: switching off is
`enabled`.

A connection's `attempt` is `{lifetime_s, per_minute}`, both whole:
`lifetime_s` at least 20, twice the core's timeout of a call of the agent
(velpay v0.10.0, DM-331); `per_minute` at least 1. `lifetime_s` -- how long
an attempt to pay lives at the agent: velpay gives the agent this number with
every payment and takes a pending attempt the agent no longer knows as
expired after it. `per_minute` -- how many new
orders at the agent the connection takes in any 60 seconds: over it velpay
refuses the page before the agent is called (`agent_unavailable`, the page's
alone), so no stream of tokens sends the merchant's agent more (velpay
v0.9.0, DM-315). Both connections here take 60.

Switching a connection off is a new tag with `enabled: false` (or the channel
taken out of the profile) and that version in the passport -- no release of
code.

CI checks every profile by velpay at its pinned tag
(`.github/workflows/ci.yml`) -- the gate of this package's release button.
velpay checks this package at its pinned tag in its `package.yml`, an alarm
that does not stop velpay's release. When the form of the package changes:
a release of velpay, then a commit here pinning it with the new data, then
the release of this package, then velpay moves its pin.

| profile | for |
| -- | -- |
| `ua-test` | test stands and previews: the agent's public test merchant `test_merch_n1` only, never a live connection |
| `ua` | the live instance of the shop: its own account `goodo_pro`; its secret in that instance's passport alone |

The secrets (`merchantSecretKey` of each connection) are never here: each is
its entry of `VELPAY_CONNECTION_SECRETS` in the passport of the instance that
uses the profile. An enabled connection the profile names needs its entry to
take payments; without it velpay still starts, the connection is `no_secret`
and offers nothing, and says so in `/health` (`details.secrets`, `warnings`)
and in its log (velpay v0.10.0, DM-327). A connection switched off or taken
out of the profile still needs it
while payments started on it are not finished: velpay finishes them by the
agent's callbacks and its reconciliation (TZ 10.10). Keep the secret in the
passport, and the connection in this package, until `/health` shows no
`stranded` payments for it; a connection with started payments and no
secret, or gone from the package, is `stranded` in `/health` and an error in
velpay's log.
