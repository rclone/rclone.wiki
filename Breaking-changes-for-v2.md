# Breaking changes for v2

Here is a list of design mistakes in rclone which we'd like to fix at some possible v2.0.

These will involve some backwards incompatibility.

We could possibly mitigate this with a --v2 flag for people to try these in advance.

Note that rclone 1.0 should not selfupgrade to 2.0 unless requested specifically by the user.

## Units for SizeSuffix

Currently all SizeSuffix numbers when expressed without a suffix are in kByte and the `B` suffix was introduces as an awkward workaround for this.

So `--min-size 2` sets the minimum size to 2k not 2 bytes.

This was done for backwards compatibility with rsync and is a mistake in retrospect - numbers without a suffix should be in bytes.

Making rclone emit a warning if no suffix is detected might be a good idea.

## Creating containers by default

This is specific to bucket based backends like s3, azureblob, gcs etc.

If you try to create a file `remote:bucket/file.txt` rclone will automatically try to create the container `bucket`.

This causes no end of problems with people attempting to lock down their buckets and with not quite 100% compatible s3 clones which get the error codes wrong.

Rclone should never create buckets unless specifically asked to with `rclone mkdir remote:bucket`

## Syncing

The syncing has grown a bit untidily over the years. Here are some things to fix

- Make empty directories synced by default so `--create-empty-src-dirs` should be the default
- In `rclone move` `--delete-empty-src-dirs` should be the default
- Others?

## Other Ideas

- `--checksum` should not imply ignoring modtime (see [this post](https://forum.rclone.org/t/compare-checksum-in-addition-to-not-instead-of-modtime/36724))
- `--metadata` enabled by default
- `--fix-case` enabled by default
- `--checksum` should not fall back to `--size-only` when hash is not available, should instead use the next best available method
- Should be able to compare `size`, `modtime`, and `hash` all at the same time (`bisync` already supports this with [`--compare size,modtime,checksum`](https://rclone.org/bisync/#compare) syntax which could be adopted globally)
- For `crypt`, undecryptable dest files should be treated like any other missing-on-src file (see discussion in [#7720](https://github.com/rclone/rclone/issues/7720))
- Prune some of the duplicative flags (for example, see [#4011](https://github.com/rclone/rclone/pull/4011#issuecomment-734246794), [#4810](https://github.com/rclone/rclone/issues/4810#issue-751615318))
- Blank hashes should not be considered equal
- `copy` should error if src is a file, `copyto` should error if src is a dir
- `--max-delete` should mean the same thing for every command. It's a number of files for `sync` but a percentage (0-100) for `bisync` ([#5680](https://github.com/rclone/rclone/issues/5680)). Give the percentage its own flag (e.g. `--max-delete-percent`), which `sync` could use too.