# Work Mac (managed) notes

Things that only matter on a company-managed Mac (MDM + enterprise Chrome extensions).
Nothing here is specific to one company: no tenant ids, policy URLs or account names.

## Chrome: `option + 9` opens an extension page instead of typing `í`

### Symptom

With the [Czech Programmers layout](../keyboard/readme.md) `option + 9` should type `í`.
In Chrome it instead opens a tab like

```
chrome-extension://<extension-id>/troubleshoot/index.html
```

Every other app types `í` fine, so it is not Karabiner or the keyboard layout.

### Cause

The company-managed **Island Enterprise Extension** (force-installed through Chrome policy
`ExtensionInstallForcelist`, so it cannot be disabled or removed) declares a default
keyboard command in its manifest:

```json
"commands": {
  "open_troubleshoot_page": {
    "description": "Open the troubleshoot page",
    "suggested_key": "Alt+9"
  }
}
```

`Alt+9` on macOS is `option + 9`. Chrome extension shortcuts match the physical key,
not the character the keyboard layout would produce, so the shortcut wins over `í`.

Other defaults of the same extension that can collide with typing:
`option + shift + up/down` (password manager zoom) and `command + shift + ,`.

### Fix (UI, preferred)

1. Open `chrome://extensions/shortcuts`.
2. Find **Island Enterprise Extension** → **Open the troubleshoot page**.
3. Click into the shortcut field and clear it (✕ / Backspace) so it is empty.
4. Repeat in every Chrome profile you type Czech in (shortcuts are per profile).

The extension keeps working, it only loses the shortcut. Clearing it through the UI is the
right way because the setting is synced with the signed-in Google account, and a UI change
syncs properly.

### Fix (files, if the UI change does not stick)

Chrome must be fully quit first, otherwise it overwrites `Preferences` on exit.

Per profile (`~/Library/Application Support/Google/Chrome/<Default|Profile N>/Preferences`)
the binding lives in **two** places and both must go:

- `extensions.commands["mac:Alt+9"]` (local prefs)
- `account_values.extensions.commands["mac:Alt+9"]` (account-scoped prefs, Chrome 158+)

Removing only the first one does nothing, Chrome keeps using the account-scoped copy.
Script that does it for all profiles:

```bash
osascript -e 'tell application "Google Chrome" to quit'; sleep 3
cd ~/Library/Application\ Support/Google/Chrome
for p in Default Profile*; do
  [ -f "$p/Preferences" ] || continue
  python3 - "$p/Preferences" <<'PY'
import json, sys
f = sys.argv[1]; pref = json.load(open(f)); removed = []
for root in (pref, pref.get("account_values", {})):
    cmds = root.get("extensions", {}).get("commands", {})
    for k in [k for k, v in cmds.items() if v.get("command_name") == "open_troubleshoot_page"]:
        del cmds[k]; removed.append(k)
json.dump(pref, open(f, "w"), separators=(",", ":"), ensure_ascii=False)
print(f, "removed:", removed)
PY
done
open -a "Google Chrome"
```

Back up `Preferences` before running it. If Chrome Sync later restores the shortcut from the
server, clear it once more through `chrome://extensions/shortcuts`.

### How to find the culprit next time

- `chrome://extensions/shortcuts` lists every extension shortcut in the current profile.
- Extension manifests with a `commands` block:
  `grep -l '"commands"' ~/Library/Application\ Support/Google/Chrome/*/Extensions/*/*/manifest.json`
- Policy-forced extensions: `plutil -p "/Library/Managed Preferences/com.google.Chrome.plist" | grep -A5 ExtensionInstallForcelist`
