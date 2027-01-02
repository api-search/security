---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: malbek.io
  spf: true
hosts:
- cert_expires: Feb 12 15:37:19 2027 GMT
  host: www.malbek.io
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Malbek Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Malbek, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Malbek
provider_slug: malbek
slug: malbek-domain-security
source_filename: malbek-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.malbek.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 15:37:19 2027 GMT\n  hsts: null\ndomains:\n- domain: malbek.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/malbek/security/malbek-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Contract Lifecycle Management
- Artificial Intelligence
- Commercial Intelligence
- Clickwrap
- No‑code Integration
- Enterprise Software
---
