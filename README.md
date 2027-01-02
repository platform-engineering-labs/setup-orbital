# setup-orbital

A GitHub Action that creates an [Orbital](https://github.com/platform-engineering-labs/orbitalv3)
tree from a Treefile and adds the tree's programs to `PATH`.

```yaml
- uses: platform-engineering-labs/setup-orbital@v0
  with:
    treefile: |
      repositories {
        new {
          name = "platform.engineering/pel"
          channels { "stable" }
        }
      }

      packages {
        "platform.engineering/orbital"
      }

- run: ops version
```

The tree holds exactly the packages the Treefile lists, plus what they depend on. Every later
step in the job finds their programs on `PATH`.

## What it does

1. Looks up the newest `ops` for the runner's platform in the publisher's DNS, over HTTPS, from a
   resolver that validates DNSSEC, downloads it, and checks its SHA-512 against the record.
2. Runs `ops apply` with the Treefile, which creates the tree, sets its repositories, and
   installs the packages. Each package's signature is verified against its publisher's keys.
3. Adds `<tree>/bin` to `PATH` and sets `OPS_TREE` to the tree for the rest of the job.

The downloaded `ops` is only used to create the tree. `ops` is on `PATH` afterwards only if the
Treefile lists `platform.engineering/orbital`.

## Inputs

| Input | Description | Default |
|---|---|---|
| `treefile` | The Treefile, inline. The `amends "orbital:/treefile.pkl"` line is added if it has neither that nor an `extends` line. | |
| `treefile-path` | Path to a Treefile in the workspace. | |
| `packages` | Shorthand: packages to install, one per line. See below. | |
| `repository` | The repository `packages` are installed from: its short name, `publisher/name`, or its address. | `platform.engineering/pel` |
| `channel` | The channel `packages` are installed from. | `stable` |
| `path` | Directory to create the tree in. | `$RUNNER_TEMP/orbital-tree` |
| `version` | Version of `ops` used to create the tree. | the newest published |
| `properties` | Values for the Treefile's properties, one to a line, as `name=value`. Needs `treefile` or `treefile-path`. | |

Give at most one of `treefile`, `treefile-path` and `packages`. With none of them the tree gets
the default repository and `platform.engineering/orbital`.

## Outputs

| Output | Description |
|---|---|
| `tree` | The path of the tree. |
| `bin` | The tree's `bin` directory, which is added to `PATH`. |
| `ops-version` | The version of `ops` that created the tree. |

## A Treefile

A Treefile says everything a tree is: where its packages come from, and which packages it has.

```yaml
- uses: platform-engineering-labs/setup-orbital@v0
  with:
    treefile: |
      repositories {
        new {
          name = "platform.engineering/pel"
          channels { "stable" }
        }
        new {
          address = "s3://my-bucket/repos/example.com/internal"
          channels { "stable"; "dev" }
          priority = 1
        }
      }

      packages {
        "platform.engineering/orbital"
        "example.com/tool@1.4.0"
      }
```

- A package is named with its publisher, as `publisher/name`, optionally with `@version`.
- A repository with a lower `priority` is preferred.
- An `s3://` repository is read with the AWS credentials of the job, for example from
  `aws-actions/configure-aws-credentials` in an earlier step.

A Treefile that is kept in the repository is used by its path:

```yaml
- uses: actions/checkout@v7
- uses: platform-engineering-labs/setup-orbital@v0
  with:
    treefile-path: ./Treefile
```

## Shorthand

For packages from one repository, `packages` writes the Treefile for you:

```yaml
- uses: platform-engineering-labs/setup-orbital@v0
  with:
    packages: |
      platform.engineering/orbital
```

## Runners

Linux on x86-64 and arm64, and macOS on arm64. There is no `ops` for Windows or for macOS on
Intel, and the action fails there.

## Versions

`@v0` follows the newest 0.x release. While the version is 0.x, a minor release may change the
inputs. Pin a full version, such as `@v0.2.0`, or a commit, for a workflow that must not change.

A repository is given by its short name or by its address. A short name is looked up in the
publisher's DNS records each time the tree uses the repository, so a tree follows a repository
that its publisher moves. An address, such as `https://…` or `s3://…`, is used as it is given,
and is what to give for a repository whose publisher has no record of it. A short name needs
`ops` 0.18.0 or later: with `version` set to an older one, give `repository` as an address.

## Pinning

Pin the action to a tag or a commit. The script it runs, `setup.sh`, is part of this repository,
so it is pinned with the action. Pin `version` as well to fix the `ops` that creates the tree,
and give packages an `@version` in the Treefile to fix what is installed.

Only the newest five versions of `ops` stay published: an older one is withdrawn when a newer one
is released. A `version` that has been withdrawn fails with "has not published ops", so a pinned
`version` has to be moved forward from time to time. A package's `@version` is not withdrawn this
way.
