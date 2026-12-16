# omni-rpms

The dnf repository for [omni](https://github.com/Codega-dev/omni), for EL 10 on x86_64.

Two ways to a running server. Either one needs a fresh Rocky 10 box with a public IPv4 address
and a Doppler service token.

By hand, as root:

```bash
dnf install https://codega-dev.github.io/omni-rpms/omni-release.rpm
dnf install omni
omni deploy omni-test.codega.io
```

Hands-off, as DigitalOcean user data:

```yaml
#cloud-config
write_files:
  - path: /etc/omni/doppler.token
    permissions: "0600"
    content: dp.st.xxx
runcmd:
  - dnf install -y https://codega-dev.github.io/omni-rpms/omni-release.rpm
  - dnf install -y omni
  - omni deploy omni-test.codega.io
```

`omni-release` defines the dnf repositories (this one, PGDG, TimescaleDB, Doppler) and requires
`epel-release`; `omni` requires everything else a server needs. `omni deploy` asks for the Doppler token
when `/etc/omni/doppler.token` does not exist.

`omni-release.rpm` is always the newest signed `omni-release` package of the indexed releases.

Each release carries the signed RPMs of one build. The workflow indexes the newest three releases and
publishes the index to GitHub Pages. Signing key fingerprint:
`B894 C705 2B64 F547 3A64  CFC8 FF20 8288 35A1 3CB3`.
