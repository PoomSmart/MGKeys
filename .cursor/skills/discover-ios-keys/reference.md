# MGKeys Discovery Reference

## ipsw-diffs check mode

Use when [blacktop/ipsw-diffs](https://github.com/blacktop/ipsw-diffs) already published a `libMobileGestalt.dylib` diff for the builds you care about (common for RC→public or consecutive betas). No IPSW download required for gestalt key additions.

### Locate the diff

Browse `https://github.com/blacktop/ipsw-diffs/tree/main/iOS` for a folder named like:

```text
<major>_<minor>_<olderBuild>_vs_<major>_<minor>_<newerBuild>
```

Open:

```text
DYLIBS/usr/lib/libMobileGestalt.dylib.md
```

Raw file (for `curl` / agent fetch):

```text
https://raw.githubusercontent.com/blacktop/ipsw-diffs/main/iOS/<folder>/DYLIBS/usr/lib/libMobileGestalt.dylib.md
```

Example (iOS 27.2 public vs prior seed):

```text
27_2_24B5099f_vs_27_2_24B5110a/DYLIBS/usr/lib/libMobileGestalt.dylib.md
```

Pick the folder whose **newer** build matches the iOS version you are recording in MGKeys (`versions/version-27.2.txt` uses marketing version `27.2`, not only the build letter).

### What to extract from the markdown

| Signal | Use |
|--------|-----|
| Added `_MobileGestalt_get_*` / `_MobileGestalt_copy_*` | Primary gestalt key names (via symbol → PascalCase rule below) |
| Added 22-char `A-Za-z0-9+/` strings | Obfuscated hashes; must be verified |
| Added kebab-case strings (e.g. `supports-faceprint`) | Often DeviceTree plaintext on iOS 27+; map to PascalCase gestalt key if one exists, do not add kebab hash unless it is in the dylib hash table |
| Removed hashes / symbols | Update snapshot and legacy via `comm -23` logic; confirm with `sync_discovered_keys.py` if doing full discover later |

### Symbol → MGCopyAnswer name

Same rule as `discover.sh`:

```bash
# deviceSupportsFaceprint → DeviceSupportsFaceprint
echo 'deviceSupportsFaceprint' | awk '{print toupper(substr($0,1,1))substr($0,2)}'
```

This is **not** always the string passed to `MGCopyAnswer`. When verification fails, decompile the getter in IDA (shared-cache `.i64` preferred) and read the literal question string.

### Verify hashes (required)

```bash
python3 - <<'PY'
from obfuscate import calculate_obfuscated_key
for name in ("DeviceSupportsFaceprint", "PumpkinMode"):
    print(calculate_obfuscated_key(name), name)
PY
```

Only commit `deobfuscated.py` entries where `calculate_obfuscated_key(name)` equals the hash you are adding. The ipsw-diffs markdown often lists the correct strings near the wrong hash.

### Apply changes (gestalt-only delta)

```bash
PREV=27.0
VERSION=27.2
# new_hashes.txt: one obfuscated hash per line from ipsw-diffs (after obfuscate.py verification)

sort -u "versions/version-${PREV}.txt" new_hashes.txt > "versions/version-${VERSION}.txt"
# Edit deobfuscated.py + hashes.txt (keep hashes.txt sorted; add same keys as new_hashes.txt)

python3 populate_versions.py
python3 gen_mapping.py
python3 gen_mapping.py   # second pass if // iOS comments were missing
```

If you already have `versions/version-${VERSION}.txt` from an earlier beta diff, merge **additional** public-release hashes into that file instead of copying from `PREV`.

Update README **only**: `The keys are currently based on iOS <VERSION>.`

### When to still extract the dylib

- No ipsw-diffs folder yet, or the diff is not enough for a full hash snapshot
- Need the authoritative full hash list, not an incremental delta
- Non-gestalt / DeviceTree obfuscated keys (`ipsw extract --remote --dtree`, then `recover_from_dtree.py`)
- Removed keys or large string-table churn the diff does not explain
- After Option C, optional reconcile: one Option B run, then replace the incremental snapshot with `discover.sh` output

Use Option A only to keep the dyld shared cache for IDA, or when `ipsw` is older than 3.1.762.

## Option B: dylib from an IPSW URL (gestalt-only)

Requires `ipsw` **≥ 3.1.762** ([v3.1.762](https://github.com/blacktop/ipsw/releases/tag/v3.1.762): `ipsw dyld extract` takes an IPSW or URL and writes the named dylib without a prior `ipsw extract --dyld`). Check with `ipsw version`.

```bash
DEVICE=iPhone15,2
VERSION=27.2
ARCH=arm64e

ipsw download ipsw --device "$DEVICE" --version "$VERSION" --urls
# Copy the Restore.ipsw URL from that output. Unindexed betas: use the Apple URL directly.

ipsw dyld extract "$URL" libMobileGestalt.dylib \
  --device "$DEVICE" --arch "$ARCH" --output . --force

./discover.sh && ./deobfuscate.sh "$ARCH"
./discover-version.sh "$DEVICE" "$VERSION" --post-process-only

comm -13 <(sort versions/version-<PREV>.txt) <(sort "versions/version-${VERSION}.txt")
comm -23 <(sort versions/version-<PREV>.txt) <(sort "versions/version-${VERSION}.txt")
```

`--device` picks one device's cache on a universal IPSW. `--arch arm64e` picks the cache when several architectures are present. With a URL, the dylib lands in `--output` (the current directory when `--output` is omitted). `--all` and `--stubs` still need a `dyld_shared_cache` file.

On 3.1.762 and 3.1.763, if that SystemOS image has no cache reader, `dyld extract` range-copies the cache into a temp directory (about 7 GiB, 84 files, for iPhone19,2 on 27.3), extracts the dylib, and deletes the temp copy. Network cost is the cache, not the 10–15 GiB IPSW. The cache is not left on disk. **3.1.763** prints progress during that copy.

DeviceTree without the IPSW, only when non-gestalt recovery needs it:

```bash
ipsw extract --remote --dtree --output . "$URL"
./dump-dtree.sh "$(find . -name 'DeviceTree*' -type f -not -name '*.json' | head -1)"
```

Do not follow that with `ipsw extract --dyld --remote` or `dump-dtree.sh -d -v`.

`discover-version.sh --remote-extract` is the pre-3.1.762 path. It still runs `ipsw extract --dyld --remote` / `ipsw download ipsw --dyld` and keeps the cache under `dyld_shared_cache/`. Use it only when `ipsw dyld extract <URL>` is unavailable.

For an unindexed beta:

```bash
ipsw dyld extract "https://updates.cdn-apple.com/path/to/restore.ipsw" \
  libMobileGestalt.dylib --device iPhone16,1 --arch arm64e --output . --force
```

Beta builds are stored under the final version number, so beta 5 of iOS 27.0 uses `versions/version-27.0.txt`.

## Option A: full IPSW once (keep the cache, or old ipsw)

```bash
DEVICE=iPhone15,2
VERSION=26.6          # or use VERSION=27.0 with a beta BUILD
BUILD=23G71
CACHE=dyld_shared_cache/${BUILD}__${DEVICE}

# Download once (~10 GB); keep until dylib + dtree extracted
ipsw download ipsw --device "$DEVICE" --build "$BUILD" --confirm
IPSW=$(find . -maxdepth 1 -name "*_${BUILD}_*.ipsw" | head -1)

# Extract dyld + dylib
mkdir -p "$CACHE"
ipsw extract --dyld "$IPSW" --output "$CACHE"
# Cache may land in nested subdir:
INNER="$CACHE/${BUILD}__${DEVICE}"
ipsw dyld extract "$INNER/dyld_shared_cache_arm64e" libMobileGestalt.dylib --output "$INNER"
cp "$INNER"/libMobileGestalt*.dylib ./libMobileGestalt.dylib

# Extract DeviceTree from same IPSW
ipsw extract --dtree "$IPSW"
./dump-dtree.sh "$(find . -name 'DeviceTree*' -type f -not -name '*.json' | head -1)"

# Optional: rm -f "$IPSW"
```

Prefer Option B when the only artifact you need is `libMobileGestalt.dylib`.

## Post-process only (after local extract)

```bash
./discover.sh && ./deobfuscate.sh arm64e
./discover-version.sh iPhone15,2 26.6 --post-process-only
```

## Secondary recovery

```bash
python3 recover_from_dtree.py
python3 recover_from_all_dtrees.py   # batch im4p files
python3 guess_keys.py
```

## IDA reverse engineering

For unresolved hashes, open the IDA database produced from the dyld shared
cache rather than only `libMobileGestalt.dylib`:

```text
dyld_shared_cache/<BUILD>__<DEVICE>/dyld_shared_cache_arm64e.i64
```

Search the hash, follow data xrefs into MobileGestalt tables, and decompile
the associated lookup functions. Record evidence-based hints in
`keys_desc.py`; retain `NULL` mappings when no semantic name is established.

## Simulator-only hashes

```bash
./extract-sim-hashes.sh
./extract-sim-hashes.sh libMobileGestalt_sim.dylib arm64
./extract-sim-hashes.sh --no-post-process
./extract-sim-hashes.sh --no-discover
```

Discovery uses `DYLIB=... SKIP_MAYBE_NON_GESTALT=1 ./discover.sh --arch arm64` then `python3 sync_discovered_keys.py --legacy-only`. Do not run `discover-version.sh`, `deobfuscate.sh`, or `extract-hashes.sh` against the simulator dylib.

## Hashcat (last resort)

```bash
./combine-hashes.sh
python3 gen_md5.py
python3 gen_mapping.py
# run hashcat on md5hashes.txt, then update deobfuscated.py manually
```

## Obfuscation algorithm

```
MD5("MGCopyAnswer" + key) → base64 → truncate to 22 chars
```

Implemented in `obfuscate.py` as `calculate_obfuscated_key()`.

## Scripts to avoid combining (redundant fetches)

`discover-version.sh --remote-extract` and `extract-version-hashes.sh --remote-extract` still download the dyld shared cache. For gestalt-only work on `ipsw` ≥ 3.1.762, run `ipsw dyld extract <URL> libMobileGestalt.dylib` once instead.

Do not run these in sequence for the same version:

1. `extract-version-hashes.sh --remote-extract`
2. `discover-version.sh --remote-extract`
3. `dump-dtree.sh -d <DEVICE> -v <VERSION>`
4. `ipsw extract --dyld --remote` after `ipsw dyld extract <URL>`

Use Option B for the dylib. Add `ipsw extract --remote --dtree` only when DeviceTree recovery needs it. Use Option A when the shared cache must stay on disk.
