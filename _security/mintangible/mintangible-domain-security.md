---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: mintangible.io
  spf: true
hosts:
- cert_expires: Dec 24 15:35:18 2026 GMT
  host: mintangible.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MINTangible Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MINTangible, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MINTangible
provider_slug: mintangible
slug: mintangible-domain-security
source_filename: mintangible-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mintangible.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 24 15:35:18 2026 GMT\n  hsts: false\ndomains:\n- domain: mintangible.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mintangible/security/mintangible-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
