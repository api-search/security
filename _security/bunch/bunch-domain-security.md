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
  domain: bunch.capital
  spf: true
hosts:
- cert_expires: Jan 26 12:07:21 2027 GMT
  host: www.bunch.capital
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: ai.bunch.capital
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Bunch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bunch, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bunch
provider_slug: bunch
slug: bunch-domain-security
source_filename: bunch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bunch.capital\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 12:07:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ai.bunch.capital\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: bunch.capital\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bunch/security/bunch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Private Markets
- Fund Administration
- Fund Operations
- Venture Capital
- Private Equity
- SPV
- Artificial Intelligence
- Fund Management
---
