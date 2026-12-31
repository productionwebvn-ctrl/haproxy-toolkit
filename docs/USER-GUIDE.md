# HAProxy Toolkit — User Guide

HAProxy Toolkit is a plugin for IntelliJ IDEA and the other JetBrains IDEs (2024.3 and newer) that
gives `haproxy.cfg` files the support the IDE gives to code: highlighting, completion, navigation,
quick documentation, reformatting, fourteen inspections with quick-fixes, a routing view and a request
simulator. It makes no network connections and works offline. HAProxy itself is only needed for
[Check with HAProxy](#check-with-haproxy).

- Marketplace page: https://plugins.jetbrains.com/plugin/35928-haproxy-toolkit
- Issues and feature requests: https://github.com/productionwebvn-ctrl/haproxy-toolkit/issues

## Installation

*Settings | Plugins | Marketplace*, search for **HAProxy Toolkit**, click *Install* and restart the
IDE when asked. Open any HAProxy configuration file; the icon in the editor tab shows that it is
recognised (see [Which files are recognised](#which-files-are-recognised)).

## Features

### Editing

- **Syntax highlighting** of sections, keywords, rule actions, options, sample fetches, converters,
  variables, strings, numbers and comments. Colours are configurable in
  *Settings | Editor | Color Scheme | HAProxy*.
- **Completion** (`Ctrl+Space`) that knows the context: keywords valid in the current kind of
  section, the second word of `option …` and `timeout …`, the actions valid for each
  `http-request` / `http-response` / `tcp-request …` rule set, bind and server options, sample
  fetches and converters (also inside `%[…]` log-format expressions), and the backend, ACL, server
  and resolvers names declared in the configuration.
- **Quick documentation** (`Ctrl+Q` / `F1`) for keywords, actions, options, fetches and converters:
  the usage syntax, the sections where the keyword is allowed, the release that introduced it and a
  link to the matching entry of the official manual.
- **Navigation**: `Ctrl+B` / `Ctrl+Click` goes from `use_backend` or `default_backend` to the
  backend, from an `if` / `unless` condition to the `acl` line, from `from` to the defaults section.
  *Find Usages* and *Rename* work on these names everywhere at once. A gutter icon on each backend
  lists the rules that route to it.
- **Reformat Code** (`Ctrl+Alt+L`): section bodies are indented consistently; columns you aligned
  by hand are kept.
- **Structure view** of the sections, **folding** of section bodies, highlighting of the `.if` /
  `.elif` / `.else` / `.endif` conditional blocks; *Comment with Line Comment* (`Ctrl+/`).
- **Live templates**: type the abbreviation and press `Tab`.

  | Abbreviation | Inserts |
  |---|---|
  | `fe` | Frontend that sends everything to one backend |
  | `be` | Backend with an HTTP health check |
  | `defaults` | Defaults section with sensible timeouts |
  | `statspage` | Statistics page |
  | `bindssl` | HTTPS bind line |
  | `httpsredirect` | Redirect plain HTTP to HTTPS |
  | `ratelimit` | Limit requests per client address |

### Multi-file configurations

Backends, defaults, resolvers, mailers, peers, cache, fcgi-app and http-errors sections are looked
up in the current file first and then in the other HAProxy files of the project, so a configuration
split over several files (for example `haproxy/conf.d/*.cfg`) is supported. ACLs are local to their
section, as in HAProxy itself.

## Tools

The **HAProxy Toolkit** submenu is in the context menu of the editor and of the Project view, and in the
*Tools* menu, whenever an HAProxy configuration is open or selected. The results are shown in the
**HAProxy** tool window at the bottom. In its trees, one click shows the line of a node in the editor;
`Enter` or a double click also moves the focus there.

### Check with HAProxy

Runs `haproxy -c -f <file>` with the HAProxy installed on your computer: the same check you would run
before a reload. Messages are listed in the *Check* tab and underlined in the editor until you
change the file. Messages that name a section but no line are shown on the section header.

- **It checks for this computer**: users, groups, certificates and other files named in the configuration
  must exist here, or HAProxy reports them as errors although they may be fine on the server. The
  *Check* tab says so when it sees such messages.
- **When it runs**: only when you choose it. There is no automatic mode.
- **The program** is looked up on `PATH` and in the usual folders, or set in
  *Settings | Languages & Frameworks | HAProxy*. The path is stored on your computer and not in the
  project, so a shared project cannot make your IDE run another program.
- **Unsaved changes are saved first**, because HAProxy reads the file from disk. The plugin does not write
  a temporary copy next to the file: a running HAProxy that is pointed at the folder would load it too.
- **Trusted projects only**. HAProxy runs the Lua files that a configuration loads even when it only
  checks it, so do not check configurations you do not trust.
- The working directory is the folder of the file. The check stops after 30 seconds, for example when
  HAProxy waits for a name server, and can be cancelled in the status bar.
- **One file is checked**, on its own. Part of a split configuration may be reported as incomplete.
  Certificates, user names and included files must exist on your computer, or HAProxy reports them.

### Routing view

The *Routing* tab shows the file in the editor as a tree: frontend or listen section → condition, with
the ACLs it uses → backend → servers. It is refreshed shortly after you stop typing. A rule that names a
missing backend is red; a name built at run time (`%[…]`) is marked as such; backends that no
rule in the file names are listed at the end.

### Request simulator

In the *Simulator* tab choose the frontend, enter a method, host, path (or paste a full URL) and any
headers, and press *Simulate*. The result is the backend and the list of rules in the order HAProxy runs
them, each with the reason why it applies or does not. The result is updated when you edit the file.

**Evaluated**: `path`, `pathq`, `hdr(name)` and `req.hdr(name)`, `method`, `ssl_fc`; the variants
`_beg`, `_end`, `_sub`, `_dir`, `_dom`, `_reg` of `path` and `hdr`, and the same with `-m`; `-m found`;
`-i`; the `lower` and `upper` converters; `METH_…`, `TRUE` and `FALSE`; named and anonymous ACLs, several
`acl` lines with one name, `!`, `or`, `||`, `if` and `unless`.

**Everything else is reported as "cannot evaluate"**, for example `src`, stick tables, variables, values
in files, other converters, or environment variables. The simulator then lists what may happen
instead of one answer. The same goes for lines inside `.if` blocks, and for conditions on a path,
method or header that an earlier `http-request` rule may have rewritten.

`http-request` and `redirect` rules that end the request before a backend is chosen (`deny`, `redirect`,
`return` …), `monitor-uri`, the statistics address and unconditional `tcp-request` rejections are taken
into account. The simulation ends when the backend is chosen: the rules of the backend are not
run. Headers you did not enter count as absent. Regular expressions are run by Java; syntax known to
differ from PCRE is reported as not evaluated, and an HAProxy built without PCRE may still behave
differently.

### Compare configurations

Select two configurations in the Project view and choose *Compare Configurations…*; with one file, you are
asked for the older one. The *Compare* tab lists added, removed and changed sections, servers, settings
and rules, and rules whose order changed. Comments, blank lines, indentation, quoting style, the order of
sections and the order of lines where it normally does not matter (including `server` and `acl` lines) are
ignored. A renamed section is shown as one removed and one added.

## Inspections

All inspections are in the **HAProxy** group of *Settings | Editor | Inspections*, where the
severity of each one can be changed or the inspection disabled. Quick-fixes are applied with
`Alt+Enter` on the highlighted text. Problems of the whole project are listed by
*Code | Inspect Code*.

| Inspection | Default severity | What it reports | Quick-fix |
|---|---|---|---|
| Undefined ACL or server | Error | An ACL used after `if` / `unless`, or a server named by `use-server`, that is not declared in the same section. HAProxy refuses to start with such a configuration. | *Declare ACL '…'* adds an `acl` line to the section |
| Reference to a section that does not exist | Warning | The backend of `use_backend` / `default_backend`, the defaults section after `from`, or a resolvers, mailers, peers, cache, fcgi-app or http-errors section that is declared nowhere in the project. | *Create backend '…'* (for backends) |
| Duplicate section name | Error | A section whose name is already taken by an earlier section of the same kind. A `listen` section acts as frontend and backend at once, so it clashes with both. | — |
| Duplicate server name | Warning | `server` lines that repeat a name inside one backend or listen section. | — |
| Keyword not allowed in this section | Error | A keyword placed in a kind of section that does not accept it, for example `bind` in a backend. The message lists the sections where the keyword is valid. | — |
| Unknown keyword | Weak warning | A line starting with a word that the HAProxy manual does not list for this kind of section; usually a typo. | — |
| Directive removed from HAProxy | Warning | Directives that old releases accepted and current ones reject (`reqrep`, `rspadd`, `block`, `contimeout`, `nbproc`, `bind-process`, `option forceclose`, `option http-tunnel` …), with what to use instead. | *Replace with '…'* where the replacement is a rename (`contimeout`, `clitimeout`, `srvtimeout`, `redispatch`) |
| Missing timeouts | Warning | A frontend without `timeout client`, or a backend without `timeout connect` and `timeout server`, taking inherited `defaults` into account. Nothing is reported when the defaults may come from another file. | *Add timeout …* inserts the missing lines |
| Unused ACL | Warning | An ACL declared but never used in a condition of its section. | *Remove unused ACL '…'* |
| Rule written after a later stage | Warning | A rule placed below a rule of a later processing stage. HAProxy runs `tcp-request connection`, then `tcp-request session`, `tcp-request content`, `http-request`, `redirect`, `use_backend` and `use-server` in that order, whatever the file order. | *Move rule to where HAProxy runs it*, offered only when the move cannot change the behaviour |
| Timeout without a unit | Warning | A timeout given as a bare number below 100, such as `timeout client 30`, which HAProxy reads as milliseconds. | *Change to '30s'* / *Change to '30ms'* |
| HTTP setting in a TCP proxy | Warning | HTTP-only lines (`http-request` rules, `redirect`, `option httplog` …) in a frontend or backend that runs in TCP mode. When nothing sets the mode, HAProxy uses TCP. Not reported when the defaults may come from another file, or for a TCP frontend that can be upgraded to HTTP. | — |
| Unused backend | Weak warning | A backend that no `use_backend` / `default_backend` rule, stick-table reference or sample expression in the file mentions. Files that contain only backends are skipped, and so are configurations that choose the backend at run time with an expression. | — |
| Not available in the target HAProxy version | Warning | Sections, keywords, rule actions, bind and server options, sample fetches and converters newer than the release chosen in the settings (see below). Nothing is reported with the default setting *Newest*. | — |

The keyword lists, the sections each keyword is valid in and the release that introduced each
keyword are generated from the official HAProxy configuration manuals, currently releases 2.4, 2.6,
2.8, 3.0, 3.1, 3.2, 3.3, 3.4 and 3.5. Only names and usage signatures are taken from the manuals.

## Settings

*Settings | Languages & Frameworks | HAProxy* has two options.

**HAProxy program** is the path used by [Check with HAProxy](#check-with-haproxy). Leave it empty to
find the program on `PATH`. It is stored on your computer, for all projects.

**Target HAProxy version** is stored per project (in `.idea/haproxy.xml`):

- **Newest (no version check)** — the default. Every keyword of the newest manual is accepted.
- **3.5, 3.4, 3.3, 3.2, 3.1, 3.0, 2.8, 2.6, 2.4** — the release your servers run. Every section,
  keyword, action, option, fetch or converter that this release does not have yet is reported by
  the *Not available in the target HAProxy version* inspection, for example
  `'guid' needs HAProxy 3.0 or newer; this project targets 2.8`.

Open files are re-checked as soon as the setting is applied.

Other settings live in the standard IDE pages: colours in *Settings | Editor | Color Scheme |
HAProxy*, inspection severities in *Settings | Editor | Inspections | HAProxy*, live templates in
*Settings | Editor | Live Templates | HAProxy*, file name patterns in *Settings | Editor | File
Types | HAProxy Config*.

## Which files are recognised

A file is opened as HAProxy configuration when one of these holds:

1. its name is `haproxy.cfg` or `haproxy.conf`;
2. its name matches `haproxy*.cfg`, `haproxy*.conf` or `*.haproxy.cfg` (for example
   `haproxy-prod.cfg`, `site.haproxy.cfg`);
3. its extension is `.haproxy`;
4. its extension is `.cfg` and one of its three nearest parent folders is named `haproxy` (for
   example `/etc/haproxy/conf.d/backends.cfg`).

For any other name, right-click the file in the Project view (or the editor tab) and choose
**Override File Type → HAProxy Config**; the IDE remembers the choice for that file. To recognise
a whole naming scheme, add a pattern to *Settings | Editor | File Types | HAProxy Config*.

## FAQ

### My file is not recognised

Check the rules above: the file type is chosen by name, not by content. A file called
`lb.cfg` in a folder called `loadbalancer` matches none of them. Either rename it to one of the
patterns, use *Override File Type → HAProxy Config* on the file, or add your pattern under
*Settings | Editor | File Types | HAProxy Config*. If the file is already assigned to another type
(for example *Text* or an INI/properties plugin), the same *Override File Type* menu lets you
change it.

### A valid keyword is reported as unknown

The *Unknown keyword* inspection follows the HAProxy 3.5 manual. A keyword can be reported although
your HAProxy accepts it when:

- it is only present in a patched or vendor build, or in a release newer than the manual the plugin
  was generated from;
- it is written in a section where the manual does not list it (then the message of the *Keyword
  not allowed in this section* inspection names the sections where it is valid);
- it is a keyword of a section type the plugin does not know; such sections are not checked at all.

The inspection has the lowest severity, *Weak warning*, so that it never blocks you. You can lower
it further or disable it in *Settings | Editor | Inspections | HAProxy | Unknown keyword*. Please
also open an issue with the keyword and the HAProxy release, so that it can be added.

### How do I report a bug?

- **An exception in the IDE**: the red exclamation icon in the status bar opens the *IDE Fatal
  Errors* dialog. For errors coming from this plugin it shows a **Report to HAProxy Toolkit
  (GitHub)** button, which opens a new GitHub issue in your browser, pre-filled with the plugin
  version, the IDE build and the stack trace. Nothing is sent until you submit the issue on GitHub,
  and you can edit the text before that.
- **A wrong or missing warning, completion or highlighting**: open an issue at
  https://github.com/productionwebvn-ctrl/haproxy-toolkit/issues with the smallest configuration
  snippet that shows the problem, the HAProxy release it is meant for, the plugin version
  (*Settings | Plugins | Installed | HAProxy Toolkit*) and the IDE build (*Help | About*).

## Privacy

The plugin reads only the files you open and the HAProxy files of the project for name lookup. It
has no telemetry and makes no network requests. Its only external actions are the browser page
opened when you click *Report to HAProxy Toolkit (GitHub)* or a manual link in quick documentation, and
the HAProxy program on your computer, started when you choose *Check with HAProxy*. HAProxy itself may
ask your name server for the addresses of servers in the configuration.
