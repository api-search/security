---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: testrigor.com
  spf: true
hosts:
- cert_expires: Feb 14 06:15:30 2027 GMT
  host: testrigor.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: testRigor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for testRigor, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: testRigor
provider_slug: testrigor-com
slug: testrigor-com-domain-security
source_filename: testrigor-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: testrigor.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 06:15:30 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: testrigor.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/testrigor-com/security/testrigor-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Test Automation
- Software Testing
- Artificial Intelligence
- End-to-End Testing
- Quality Assurance
- MCP
---
