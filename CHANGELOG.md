# Changelog

All notable changes to this project are documented here. Releases are cut by
pushing a `vX.Y.Z` tag; the release workflow publishes the matching section.

## [Unreleased]

- Added: `ans_features_adcs_cert_authority` (Windows Server feature `ADCS-Cert-Authority`, tag `adcs`) and
  `ans_features_web_server` (`Web-Server`, tag `iis`), for the ans-adcs PKI hosts.
- Added: `ans_features` role, which adds or removes OpenSSH Server (and starts `sshd`) and Telnet Client on Windows
  Server 2025 and Windows 11, one variable per feature.
- Added: Shared files from `ans-template`.
