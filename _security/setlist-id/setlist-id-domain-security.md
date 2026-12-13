---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: setlist.id
  spf: true
hosts:
- cert_expires: Feb 10 00:31:20 2027 GMT
  host: setlist.id
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Setlist.ID Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Setlist.ID, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Setlist.ID
provider_slug: setlist-id
slug: setlist-id-domain-security
source_filename: setlist-id-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: setlist.id\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 00:31:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: setlist.id\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/setlist-id/security/setlist-id-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Music
- DJ
- Audio Analysis
- Tracklist
- Streaming
---
