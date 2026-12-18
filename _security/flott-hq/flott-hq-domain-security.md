---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: flotthq.com
  spf: true
hosts:
- cert_expires: Dec 19 03:52:54 2026 GMT
  host: www.flotthq.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Flott Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flott, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Flott
provider_slug: flott-hq
slug: flott-hq-domain-security
source_filename: flott-hq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.flotthq.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 19 03:52:54 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: flotthq.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flott-hq/security/flott-hq-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Operations
- ERP
- Logistics
- Operational Control
- Business Applications
- Artificial Intelligence
- Y Combinator
---
