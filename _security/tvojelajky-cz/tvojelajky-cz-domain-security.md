---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: tvojelajky.cz
  spf: true
hosts:
- cert_expires: Jan  4 18:38:19 2027 GMT
  host: tvojelajky.cz
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TvojeLajky.cz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TvojeLajky.cz, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TvojeLajky.cz
provider_slug: tvojelajky-cz
slug: tvojelajky-cz-domain-security
source_filename: tvojelajky-cz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tvojelajky.cz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 18:38:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tvojelajky.cz\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tvojelajky-cz/security/tvojelajky-cz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Instagram
- TikTok
- Followers
---
