---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: coarena.ai
  spf: false
hosts:
- cert_expires: May 17 16:47:52 2027 GMT
  host: coarena.ai
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CoArena Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CoArena, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: CoArena
provider_slug: coarena
slug: coarena-domain-security
source_filename: coarena-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coarena.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 17 16:47:52 2027 GMT\n  hsts: null\ndomains:\n- domain: coarena.ai\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coarena/security/coarena-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
