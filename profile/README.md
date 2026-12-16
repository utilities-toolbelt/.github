# Utilities Toolbelt

Command-line tools for household utility accounts: electric, internet, water and sewer bills, usage and payment history.

One tool can make a payment, and says so in bold. The others read, and two of them can open the utility's own payment page for you.

| Tool | Service | What it does |
|---|---|---|
| [`fpl`](https://github.com/utilities-toolbelt/fpl-cli) | Florida Power & Light (electric) | Reads the balance, bills, energy usage and outages. **Makes a payment** from the bank account on file, and asks first unless you pass `--force`. |
| [`xfin`](https://github.com/utilities-toolbelt/xfinity-cli) | Xfinity (internet) | Reads the account, balance, statements, plan, equipment, outages and scheduled payments. |
| [`tojfl`](https://github.com/utilities-toolbelt/town-of-jupiter-fl-cli) | Town of Jupiter, Florida (water) | Reads the balance, bills, usage and transactions. Looks up the amount due and opens the payment page; you pay there. |
| [`lrfl`](https://github.com/utilities-toolbelt/loxahatchee-river-fl-cli) | Loxahatchee River District, Florida (sewer) | Reads the balance, charges, service status and payment history by account number, with no sign-in. Opens the payment page; you pay there. |

## Getting started

Each repository's README has its install steps, its sign-in and every command. Most of the tools are written in Rust and install from source, for example:

```sh
cargo install --git https://github.com/utilities-toolbelt/xfinity-cli --locked
xfin --help
```

On macOS, `make install` from a checkout, where a repository has it, also signs the program, so the keychain's permission for it survives an update.

- **Sign-in:** you sign in as yourself, to your own account. Passwords, keys and sessions are kept in your operating system's keychain, or in a file encrypted under a key held there.
- **Several logins:** a tool that keeps more than one login takes `--profile <name>` to say which.
- **Scripts and agents:** `--json` prints machine-readable output.

## Unofficial

Everything here is unofficial: none of it is affiliated with or endorsed by a company or agency it names. Many of these services publish no API for their customers, so a change on their side can break a tool without notice. Use a tool only with your own account, and check that the service's terms allow it.

## License

Each repository is licensed under the GNU Affero General Public License, version 3 only (AGPL-3.0-only); see its LICENSE.
