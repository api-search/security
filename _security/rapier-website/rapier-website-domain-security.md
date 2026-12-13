---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: rapier.website
  spf: true
hosts:
- cert_expires: Jan 31 20:16:31 2027 GMT
  host: rapier.website
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rapier Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rapier, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Rapier
provider_slug: rapier-website
slug: rapier-website-domain-security
source_filename: rapier-website-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rapier.website\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 20:16:31 2027 GMT\n  hsts: false\ndomains:\n- domain: rapier.website\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rapier-website/security/rapier-website-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Markdown
- Open Source
- Offline
- Document Conversion
- Artificial Intelligence
---
