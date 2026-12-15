# omni-rpms

The dnf repository for [omni](https://github.com/Codega-dev/omni), for EL 10 on x86_64.

```bash
sudo curl -fsSo /etc/pki/rpm-gpg/RPM-GPG-KEY-omni https://codega-dev.github.io/omni-rpms/RPM-GPG-KEY-omni
sudo rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-omni
sudo curl -fsSo /etc/yum.repos.d/omni.repo https://codega-dev.github.io/omni-rpms/omni.repo
sudo dnf install -y omni omni-backup
```

omni needs PostgreSQL 18 from PGDG and TimescaleDB from Timescale's repository; add both first.

Each release carries the signed RPMs of one build. The workflow indexes the newest three releases and
publishes the index to GitHub Pages. Signing key fingerprint:
`B894 C705 2B64 F547 3A64  CFC8 FF20 8288 35A1 3CB3`.
