---
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: the-orbit.ch
  spf: true
hosts:
- cert_expires: Jan  9 10:01:32 2027 GMT
  host: the-orbit.ch
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The Orbit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Orbit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: The Orbit
provider_slug: the-orbit-ch
slug: the-orbit-ch-domain-security
source_filename: the-orbit-ch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: the-orbit.ch\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 10:01:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: the-orbit.ch\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/the-orbit-ch/security/the-orbit-ch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Workspace
- Meeting Rooms
- Event Venue
- Lucerne
- Switzerland
---
