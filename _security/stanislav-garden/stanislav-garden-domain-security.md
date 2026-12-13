---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: stanislav.garden
  spf: false
hosts:
- cert_expires: Feb 16 22:26:15 2027 GMT
  host: stanislav.garden
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Stanislav's Digital Garden Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stanislav''s Digital Garden, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Stanislav's Digital Garden
provider_slug: stanislav-garden
slug: stanislav-garden-domain-security
source_filename: stanislav-garden-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stanislav.garden\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 22:26:15 2027 GMT\n  hsts: false\ndomains:\n- domain: stanislav.garden\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stanislav-garden/security/stanislav-garden-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Personal
- Developers
- Portfolio
- Open Source
- Svelte
---
