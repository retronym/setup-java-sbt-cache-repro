# setup-java: exclusions for the sbt cache have no effect

With `cache: sbt`, [`actions/setup-java`](https://github.com/actions/setup-java) tries to [leave some files out of the cache](https://github.com/actions/setup-java/blob/d1374f8ac74474200d16ef8ecee22c7ae7a51880/src/cache.ts#L103-L121):

```
~/.ivy2/cache
~/.sbt
~/.cache/coursier
!~/.sbt/*.lock
!~/**/ivydata-*.properties
```

They are cached anyway.

## Reproduce

The [workflow](.github/workflows/repro.yml) has two jobs:

1. `save` creates two dummy files that match the exclusions, then lets `setup-java` save the cache.
2. `restore` restores that cache on a new runner, and fails if either file is there.

**Expected:** `restore` passes. **Actual:** `restore` fails because both files were cached.

## Cause

`@actions/cache` expands the patterns to a list of paths and passes the list to `tar`. `~/.sbt` expands to the directory itself, not its contents, so the exclusions have nothing to remove. `tar` then archives the whole directory.

## Pull requests and the base branch's cache

A second [workflow](.github/workflows/base-cache.yml) saves a dummy file in a cache on `main`, and prints it from a pull request. GitHub [documents](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching#restrictions-for-accessing-a-cache) that pull requests can read the base branch's caches.
