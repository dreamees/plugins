# @magpie-community/opencode-zapi-auth

Z-API account access for [OpenCode](https://opencode.ai) and
[magpie](https://usemagpie.ai). Provider id: `zapi-connect`.

The plugin signs in to an existing Z-API account, reads the models its API
keys can serve, and forwards requests to `api.zicc.cc` with each account's
own key. Magpie can show balance, website health and daily check-in beside
the account.

## Signing in

- **账号密码登录** — enter the account email and password. If two-factor
  authentication is on, add the 6–8 digit code from the account's
  authenticator app.
- **打开浏览器登录** — opens a local loopback page. The password is used only
  for that one request and is not stored.
- **立即注册** — opens the Z-API registration page for a new account.

Tokens and API keys are kept in magpie's local encrypted storage. They do not
appear in the public model catalog, logs or diagnostics.

## Models

After sign-in the plugin reads the models each existing API key can serve and
merges them by website group. Model ids look like `claude-sonnet-5-5--g38`:
the model name comes first and the group number comes last. Display names
keep the model, line and multiplier together, for example
`Claude Sonnet 5.5 · Claude 高智商0.55x · ZAPI`.

- Conversation, image and video models go to their own magpie pickers.
- Per-account model picker can keep only the models you want for that account.
- Named API controls can disable one website API without deleting it.
- The account card shows balance, website health and local directory status.

## Balance and check-in

Magpie's usage card can show each account's balance and daily check-in result.
On Claude Code and Codex CLI builds that support the status line, magpie can
also show the quota of the account used most recently. Keep magpie running for
automatic renewal and daily check-in.

## Updating

Magpie updates community packages from its Plugins page. The package version
follows the release in `magpie-community/plugins`, so there is no separate
download to manage.

## License

[MIT](LICENSE).
