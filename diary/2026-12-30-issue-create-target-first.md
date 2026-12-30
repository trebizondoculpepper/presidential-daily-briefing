# #1214 Issue creation checks the target before preparing an identity

`pdb issue create` prepared the local agent before it knew whether the target was eligible. In a
checkout it then refused, the user had already been asked for an entry and role, and a new identity
stayed in `pdb.toml`. The [effective-identity contract](../doc/design/effective-identity.md) already
says to validate the target first, so this is a repair rather than a new rule.

The reported trigger, a missing `.github/triage.toml`, had meanwhile become eligible (#1119, #1212).
The order was still wrong for every other refusal: malformed policy, a foreign `GH_HOST`, another
repository, an archived target, a missing label.

Identity preparation is now a callback that the creation service invokes once those checks pass. A
second copy of the checks in the CLI was the alternative; it would have repeated the GitHub reads
and could drift from the service. The default assignee moved after the callback, because the
employing human comes from the prepared identity. A missing entry or role is therefore reported
after the target reads instead of before them.
