# AfterSignal for Gno.land — Dead Man's Switch Inheritance Vault

**AfterSignal** is a dead man's switch for your GNOT: deposit native coin into
your vault, name a beneficiary, and keep sending a heartbeat. If you go silent
past your deadline, **anyone** can call `Release(owner)` and the whole balance
goes to your beneficiary. No custodian, no lawyer, no seed phrase in a drawer.

Built for the **Gnome Tavern Hackathon** (Gno.land on DoraHacks, submissions
close **18 Dec 2026, 01:00 UTC**). This is the Gno.land port of AfterSignal,
originally a Base Sepolia vault (ETH + tokenized stocks) automated by a
Reactive Smart Contract that released funds automatically after inactivity
(repo: github.com/bromuro94/aftersignal). Gno has no callback-automation
layer, so the trigger here is an explicit, permissionless `Release` call after
the deadline — the beneficiary or any keeper can fire it, the owner's key is
never needed.

> Testnet prototype, not audited. Do not use for real value.

## How it works

One realm, many vaults (keyed by owner address). Coins sit in the realm's
bank account; each vault keeps a ledger balance in `ugnot`
(1 GNOT = 1,000,000 ugnot) and can only pay out its own ledger amount.

| Function | Who | What |
| --- | --- | --- |
| `CreateVault(beneficiary, intervalSeconds)` + `-send` | owner | Open vault, optional initial deposit, clock starts |
| `Deposit()` + `-send <amount>ugnot` | owner | Top up; counts as heartbeat |
| `Heartbeat()` | owner | Reset deadline to now + interval |
| `SetBeneficiary(addr)` / `SetInterval(seconds)` | owner | Reconfigure (interval change restarts clock) |
| `Withdraw(amount)` | owner | Take ugnot back; counts as heartbeat |
| `Release(owner)` | **anyone** | After deadline: pay whole balance to beneficiary |
| `GetVault(owner)` / `Render("")` / `Render("<owner>")` | anyone | Read state (gnoweb Markdown) |

Safety details: deposits/withdrawals/releases require a direct user (EOA)
call (`cur.Previous().IsUserCall()`) so `unsafe.OriginSend()` can't describe a
phantom payment via an intermediate realm; only `ugnot` is accepted; ledger is
zeroed before the banker send (checks-effects-interactions); interval is
bounded (60s … ~10 years). The 60s minimum exists so a demo can show a full
release cycle; a real inheritance vault would use months.

## Status — tested locally, NOT yet deployed

- ✅ `gno fmt`, `gno lint` clean; **`gno test` 4/4 PASS** (create/deposit/
  heartbeat/withdraw, permissionless release after deadline + too-early and
  double-release aborts, guards, Render) with Gno **v1.8.1**.
- ❌ Not deployed to Onyx testnet yet — needs a funded key (faucet is
  captcha-protected, browser step) — see deploy steps below.
- Note for reproducing tests with the prebuilt binaries: they ship without
  stdlibs (`GNOROOT` points at the CI build tree). Clone the source and set
  `GNOROOT`:
  `git clone --depth 1 https://github.com/gnolang/gno.git /tmp/gno-src`
  then `GNOROOT=/tmp/gno-src gno test ./r/aftersignal/`

## Deploy to Onyx testnet (exact steps)

Network: **Onyx**, chain-id `onyx-1`, RPC `https://rpc.onyx.testnets.gno.land:443`,
explorer https://onyx.testnets.gno.land, faucet https://faucet.gno.land
(also https://onyx.testnets.gno.land/faucet).

```bash
# 0. Toolchain (official one-liner, installs gno/gnokey/gnodev to ~/.gno/bin)
curl -fsSL https://raw.githubusercontent.com/gnolang/gno/master/misc/install.sh | sh
export PATH="$HOME/.gno/bin:$PATH"

# 1. Create a key (Ivan: do this yourself, store the 24-word mnemonic safely;
#    never paste it in chat). Note the g1... address from `gnokey list`.
gnokey add ivan
gnokey list

# 2. Fund it: open https://faucet.gno.land, pick the Onyx faucet (onyx-1),
#    paste the g1... address, solve the captcha, submit. Then verify:
gnokey query bank/balances/<your-g1-addr> -remote https://rpc.onyx.testnets.gno.land:443

# 3. Point the module at your address-based namespace (must match -pkgpath).
#    Replace <your-g1-addr> in both files:
sed -i 's|gno.land/r/aftersignal/aftersignal|gno.land/r/<your-g1-addr>/aftersignal|g' \
  r/aftersignal/gnomod.toml r/aftersignal/vault_test.gno

# 4. Dry-run, then deploy. Gas fee must be in ugnot; storage deposit is
#    100 ugnot/byte and is locked on top of the fee.
cd r/aftersignal
gnokey maketx addpkg -pkgpath "gno.land/r/<your-g1-addr>/aftersignal" -pkgdir . \
  -gas-fee 5000ugnot -gas-wanted 5000000 -simulate only \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 ivan
gnokey maketx addpkg -pkgpath "gno.land/r/<your-g1-addr>/aftersignal" -pkgdir . \
  -gas-fee 5000ugnot -gas-wanted 5000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 ivan
```

Realm page: `https://onyx.testnets.gno.land/r/<your-g1-addr>/aftersignal`
(if a call fails seconds after deploy, wait — new packages are enabled
asynchronously; https://gpas.latest.testnets.gno.land explains refusals).

## Demo flow (60-second release, for the video)

```bash
PKG="gno.land/r/<your-g1-addr>/aftersignal"
RPC="https://rpc.onyx.testnets.gno.land:443"
# Owner creates a vault for <beneficiary-g1>, 60s interval, deposits 1 GNOT:
gnokey maketx call -pkgpath "$PKG" -func CreateVault \
  -args "<beneficiary-g1>" -args 60 -send 1000000ugnot \
  -gas-fee 3000ugnot -gas-wanted 3000000 -chainid onyx-1 -remote "$RPC" ivan
# Owner heartbeats (deadline resets):
gnokey maketx call -pkgpath "$PKG" -func Heartbeat \
  -gas-fee 3000ugnot -gas-wanted 3000000 -chainid onyx-1 -remote "$RPC" ivan
# Wait >60s of silence, then ANY other key releases to the beneficiary:
gnokey maketx call -pkgpath "$PKG" -func Release -args "<owner-g1>" \
  -gas-fee 3000ugnot -gas-wanted 3000000 -chainid onyx-1 -remote "$RPC" <other-key>
gnokey query bank/balances/<beneficiary-g1> -remote "$RPC"
```

## Gnome Tavern submission checklist

- [ ] Realm live on Onyx testnet; paste the realm URL (link required)
- [ ] Public GitHub/GitLab/Bitbucket repo with this code (required field)
- [ ] Demo video of the working project (required field) — 60s-interval flow above
- [ ] README (this file) with deploy steps and honest status
- [ ] Project name **without** a "Gno" prefix / official-looking branding
      ("AfterSignal" is fine)
- [ ] Submit on DoraHacks before **2026-12-18 01:00 UTC**:
      https://dorahacks.io/hackathon/gnome-tavern
- [ ] If you win: KYC before payout (winners announced ~21 Dec, KYC by ~22 Dec,
      payout ~23–24 Dec, in GNOT at market price)

Prizes (verify on the official page — older listings say $20k total): $40,000
pool paid in GNOT = $10,000 upfront across 16 projects (1st $2,000, 2nd
$1,000, 14 × $500 Builder Awards; one upfront prize per project) + up to
$30,000 conditional Builder Retention (up to 1× upfront at month 3, 2× at
month 6, tied to mainnet liveness, releases, users, transactions, community).
Judging: Technical 40%, User appeal 20%, Creativity 20%, Documentation/demo 20%.

## Layout

```
r/aftersignal/vault.gno       the realm (package aftersignal)
r/aftersignal/vault_test.gno  unit tests (gno test)
r/aftersignal/gnomod.toml     module path (edit namespace before deploy)
README.md                     this file
```

## Roadmap / honest limitations

- No automatic trigger on Gno (no Reactive-style callbacks): Release is
  permissionless but someone must send the transaction. A keeper bot or the
  beneficiary does this trivially.
- Single beneficiary, native coin only (no GRC20/tokenized stocks yet),
  no partial/streaming release, no guardian quorum.
- Retention prizes require mainnet + sustained usage — out of scope unless
  this wins and Ivan wants to keep shipping it.

## Live deployment (Onyx testnet, 2026-12-10)

- Realm: `gno.land/r/g1mepf8zvp8h30p3k6dr390905gysffmy5m03ply/aftersignal`
- Page: https://onyx.testnets.gno.land/r/g1mepf8zvp8h30p3k6dr390905gysffmy5m03ply/aftersignal
- Deploy tx: `5oUg2a8Fpj1BMz0g0kVOt7hTmX7XzQlAqRuH2C9xwu8=` (height 1756549)
- Demo flow verified live: CreateVault (1 GNOT, 60s interval, tx `qJij+13L0sMAMwKffcTYf3O0U0n0hSM27iB0XGzXZdM=`), 75s silence, permissionless Release by beneficiary key (tx `oJEsVwLmX8/mfwE7UyYWfYbQpFOIlBcSVKKy4pRAcxc=`), beneficiary balance 1,089,000 ugnot confirmed.
