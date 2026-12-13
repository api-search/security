---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: testedtemplates.com
  spf: true
hosts:
- cert_expires: Feb 22 23:32:34 2027 GMT
  host: testedtemplates.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tested Templates & Tools Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tested Templates & Tools, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Tested Templates & Tools
provider_slug: testedtemplates-com
slug: testedtemplates-com-domain-security
source_filename: testedtemplates-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: testedtemplates.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:32:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: testedtemplates.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/testedtemplates-com/security/testedtemplates-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Spreadsheet Templates
- Personal Finance
- Calculators
- MCP
- Self-Hosting
- Freelancers
---
