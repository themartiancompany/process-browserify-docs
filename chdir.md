[comment]: <> (SPDX-License-Identifier: AGPL-3.0)

[comment]: <> (----------------------------------------------------)
[comment]: <> (Copyright © 2026)
[comment]: <> (            Pellegrino Prevete)
[comment]: <> (All rights reserved)
[comment]: <> (----------------------------------------------------)

[comment]: <> (This program is free software: you can redistribute)
[comment]: <> (it and/or modify it under the terms of the)
[comment]: <> (GNU Affero General Public License as published)
[comment]: <> (by the Free Software Foundation, either version)
[comment]: <> (3 of the License.)

[comment]: <> (This program is distributed in the hope that it)
[comment]: <> (will be useful, but WITHOUT ANY WARRANTY;)
[comment]: <> (without even the implied warranty of)
[comment]: <> (MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.)
[comment]: <> (See the GNU Affero General Public License)
[comment]: <> (for more details.)

[comment]: <> (You should have received a copy of the)
[comment]: <> (GNU Affero General Public License)
[comment]: <> (with this program.)
[comment]: <> (If not, see <https://www.gnu.org/licenses/>.)

---
title: "process-browserify.chdir"
lang: en
---

# `chdir`

I have no idea what it means in `node:process`
to change directory and I've not read the OPFS
specification fully and the Javascript OPFS
implementation I've worked on have no thing
such a current directory concept, so I've
added a `CURRENT_DIR` string attribute to
the `tmcfs` cross-platform, browser compatible
`fs` module and I've made it the output of
[`process.cwd`](
  cwd.md),
so actually what `chdir` does is to rewrite the
value of `CURRENT_DIR` in the `tmcfs` module.

```javascript
> _cd =
    process.chdir;
> _ls =
    fs.readdirSync;
> _cd(
    _directory);
> _ls(
    ".");
["directory1", "directory2", "file1", ... ]
```

This document is released under the terms of the
GNU Affero General Public License version 3.
