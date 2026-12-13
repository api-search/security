---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: akonlabs.com
  spf: true
hosts:
- cert_expires: Feb 15 06:45:18 2027 GMT
  host: akonlabs.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Akon Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Akon Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Akon Labs
provider_slug: akon-labs
slug: akon-labs-domain-security
source_filename: akon-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: akonlabs.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 06:45:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: akonlabs.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/akon-labs/security/akon-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Code Analysis
- Knowledge Graph
- Developer Tools
---
