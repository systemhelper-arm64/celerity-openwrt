# celerity-openwrt

OpenWrt 25.12 (apk) feed and package for
[celerity](https://github.com/systemhelper-arm64/celerity), built by GitHub
Actions for the `ramips/mt7621` and `mediatek/mt7622` targets.

## Using as a custom feed (OpenWrt firmware build)

The repository follows the OpenWrt feed layout (`net/celerity/Makefile`). Add
it to `feeds.conf.default` (or `feeds.conf`) in an OpenWrt 25.12 build tree:

```sh
echo 'src-git celerity https://github.com/systemhelper-arm64/celerity-openwrt.git' \
    >> feeds.conf.default
./scripts/feeds update celerity
./scripts/feeds install celerity
make menuconfig        # Network -> celerity
make
```

`PKG_VERSION` in `net/celerity/Makefile` tracks the released celerity version;
the celerity release workflow updates it when it pushes a release tag here.
Bump it manually only when packaging outside the workflow. Do not override
`PKG_VERSION` on the make command line: OpenWrt propagates command-line
variables to dependency sub-makes, so zlib/openssl/pcre2 would be built with
the wrong version. The source tarball is normally fetched from the celerity
tag; for a private source repository pre-seed `dl/celerity-<version>.tar.gz`
(the release workflow builds exactly that archive).

## Targets

| Artifact | OpenWrt target | Package arch |
|---|---|---|
| `celerity-<version>-r<release>-ramips-mt7621-mipsel_24kc.apk` | `ramips/mt7621` | `mipsel_24kc` |
| `celerity-<version>-r<release>-mediatek-mt7622-aarch64_cortex-a53.apk` | `mediatek/mt7622` | `aarch64_cortex-a53` |

The packages are built against the corresponding OpenWrt 25.12.7 SDK staging
libraries and depend on `libopenssl`, `libpcre2`, `ca-bundle` (plus `libatomic`
on mipsel).

## Triggering

The workflow runs on:

- a `v*` tag push into this repository (the celerity release workflow pushes
  the release tag here after building the release binaries);
- manual `workflow_dispatch` with a `tag` input.

Artifacts are attached to each workflow run (`celerity-apk-ramips-mt7621`,
`celerity-apk-mediatek-mt7622`). After both builds succeed, the workflow also
publishes a GitHub release named with the OpenWrt package version
`v<version>-r<release>` (for example `v0.23.0-r1`) containing the apk files;
the package version follows the OpenWrt `PKG_VERSION-rPKG_RELEASE` convention.

## Required secrets (deploy keys)

Create an ed25519 keypair (`ssh-keygen -t ed25519 -N '' -f key`) per
direction and store the private key as a repository secret:

- `CELERITY_DEPLOY_KEY` (this repository) — private key of a read-only deploy
  key on the (private) `systemhelper-arm64/celerity` repository, used to check
  out the source at the release tag:
  `gh repo deploy-key add key.pub -R systemhelper-arm64/celerity`.
- `OPENWRT_PKG_DEPLOY_KEY` (in the main `celerity` repository) — private key
  of a write-enabled deploy key on this repository, used by the release
  workflow to push the release tag that triggers this build:
  `gh repo deploy-key add key.pub --allow-write -R systemhelper-arm64/celerity-openwrt`.

## Install on the router

```sh
apk add --allow-untrusted ./celerity-<version>-r<release>-<target>-<arch>.apk
# edit /etc/celerity/celerity.conf, then:
/etc/init.d/celerity enable
/etc/init.d/celerity start
```

The binary is built with `-Dembed_config=false`, so the init script always
passes `-c /etc/celerity/celerity.conf`.

## Repository layout

- `net/celerity/Makefile` — OpenWrt package definition (apk; uses meson.mk).
- `net/celerity/files/celerity.init` — procd init script.
- `.github/workflows/build-apk.yml` — CI build of the apk packages.
