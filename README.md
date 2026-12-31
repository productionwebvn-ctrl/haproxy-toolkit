# HAProxy Toolkit for JetBrains IDEs

Write `haproxy.cfg` with the help the IDE gives you for code. The plugin knows HAProxy's sections, keywords, rule actions, sample fetches, converters and the names you declare, and it points out mistakes before you reload the load balancer.

- **Install:** [JetBrains Marketplace → HAProxy Toolkit](https://plugins.jetbrains.com/plugin/35928-haproxy-toolkit) (IntelliJ IDEA, PyCharm, PhpStorm, WebStorm, GoLand, Rider, CLion, RubyMine, RustRover, DataGrip, DataSpell, Android Studio; builds 2024.3+).
- **Documentation:** [User guide](docs/USER-GUIDE.md) in this repository.
- **Bugs and ideas:** [open an issue](https://github.com/productionwebvn-ctrl/haproxy-toolkit/issues). Please attach the configuration snippet (hostnames and secrets removed), the IDE name and version, and the plugin version.
- **Release notes:** [CHANGELOG](CHANGELOG.md).

This repository holds documentation and the issue tracker. The plugin itself is closed source; the licence is the [EULA](https://gist.github.com/productionwebvn-ctrl/e556dce036e00305bd8cea3f3aefa73c) shown on the Marketplace page, and the [privacy policy](https://gist.github.com/productionwebvn-ctrl/67aa175d54778c9c2599639288cd2ddd) is short: the plugin sends nothing anywhere and works offline.

## What it checks

Problems HAProxy would only report at start-up, or never:

| Inspection | What it reports | Quick-fix |
|---|---|---|
| Rule order | A rule written below a rule of a later stage. HAProxy runs `tcp-request connection`, then `tcp-request session`, `tcp-request content`, `http-request`, `redirect`, `use_backend`, `use-server`, whatever the file order. | Move the rule, when that is safe (1.3.0) |
| Timeout without a unit | `timeout client 30` means 30 milliseconds. Values below 100 are reported, the same limit HAProxy uses for its own warning. | Add a unit (`30s`) |
| Missing timeouts | A frontend without `timeout client`, or a backend without `timeout connect` and `timeout server`, with inherited `defaults` taken into account. | Add the timeouts |
| HTTP rules in a TCP proxy | `http-request`, `redirect`, `option httplog` and similar lines in a section that runs in TCP mode (explicitly or by default). | – |
| Undefined ACL or server | An ACL used after `if` / `unless`, or a server named by `use-server`, that is not declared in the same section. HAProxy refuses to start. | Declare the ACL |
| Unused ACL | An ACL declared but never used in a condition of its section. | Remove it |
| Unknown section reference | `use_backend` / `default_backend` pointing to a backend that does not exist, a missing `defaults` after `from`, or a missing `resolvers`, `mailers`, `peers`, `cache`, `fcgi-app`, `http-errors` section. Other HAProxy files of the project are searched too. | Create the backend |
| Unused backend | A backend that nothing routes to. Files with only backends and run-time backend selection are skipped. | – |
| Misplaced directive | A keyword in a kind of section that does not accept it, for example `bind` in a backend. The message lists where the keyword is valid. | – |
| Unknown keyword | A line starting with a word the HAProxy manual does not list for this section; usually a typo. | – |
| Duplicate section / server | Two sections of the same kind with one name (a `listen` clashes with both frontends and backends); server names repeated inside one proxy. | – |
| Removed directive | `reqrep`, `block`, `contimeout`, `nbproc` and other directives that current releases reject, with the replacement. | Rename where it is a plain rename |
| Target version | Sections, keywords, actions, options, fetches and converters newer than the HAProxy release chosen in *Settings → Languages & Frameworks → HAProxy*. Default *Newest* reports nothing. | – |

## Where a request goes (1.3.0)

All of these are in the *HAProxy Toolkit* submenu of the editor, Project view and *Tools* menus.

- **Routing view**: a tree of frontends, conditions with their ACLs, backends and servers. Missing backends are marked. Click a node to go to its line.
- **Request simulator**: enter a method, host, path and headers and see which backend is chosen and why each earlier rule was not. Conditions that depend on more than the request (`src`, stick tables, map files, Lua) are shown as "cannot evaluate", never guessed.
- **Compare Configurations**: two files compared by meaning: added, removed and changed sections, servers, settings and rules, and rules whose order changed.
- **Check with HAProxy**: runs `haproxy -c -f` with the HAProxy installed on your computer and shows its messages on the lines they belong to. Only when you choose it, only in trusted projects. Tested with HAProxy 3.5.2.

## Editing help

- Completion that knows the context: keywords valid in the current section, the second word of `option …` and `timeout …`, actions valid for each `http-request` / `tcp-request` rule set, bind and server options, sample fetches and converters (also inside `%[…]`), backend, ACL, server and resolvers names.
- Navigation: go to the backend from `use_backend`, to the `acl` line from a condition, to the `defaults` section from `from`; find usages; rename everywhere at once. A gutter icon on each backend lists the rules that route to it.
- Quick documentation for keywords, actions, options, fetches and converters: syntax, where it is allowed, the release that introduced it, link to the official manual.
- Reformat Code keeps hand-aligned columns and indents section bodies consistently.
- Live templates: `fe`, `be`, `defaults`, `statspage`, `bindssl`, `httpsredirect`, `ratelimit`.
- Syntax highlighting with configurable colours, structure view, folding, `.if` blocks.

## File recognition

Recognised automatically: `haproxy.cfg`, `haproxy.conf`, `haproxy*.cfg`, `haproxy*.conf`, `*.haproxy`, `*.haproxy.cfg`, and any `.cfg` file inside a folder named `haproxy`. For other names, right-click the file and choose **Override File Type → HAProxy Config**.

## Reporting a problem

1. Check the [open issues](https://github.com/productionwebvn-ctrl/haproxy-toolkit/issues).
2. Open a new issue with: the smallest configuration that shows the problem (no real hostnames, passwords or certificates), what you expected, what happened, IDE name and build, plugin version (*Settings → Plugins → HAProxy Toolkit*).
3. For an exception, use the IDE's own error dialog: from version 1.2.0 the **Report** button opens a pre-filled issue here.

HAProxy is a trademark of its owner. This plugin is an independent project and is not affiliated with or endorsed by HAProxy Technologies.
