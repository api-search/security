---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: elimentary.com
  spf: true
hosts:
- cert_expires: Mar  5 04:53:11 2027 GMT
  host: www.elimentary.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Elimentary Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elimentary, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Elimentary
provider_slug: elimentary
slug: elimentary-domain-security
source_filename: elimentary-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.elimentary.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 04:53:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: elimentary.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elimentary/security/elimentary-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- Private Credit
- Structured Credit
- Fund Operations
- Financial Services
- Portfolio Monitoring
- Regulatory Reporting
---
