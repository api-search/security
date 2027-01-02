---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: sonovate.com
  spf: true
hosts:
- cert_expires: May 20 23:59:59 2027 GMT
  host: sonovate.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sonovate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sonovate, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sonovate
provider_slug: sonovate-com
slug: sonovate-com-domain-security
source_filename: sonovate-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sonovate.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: sonovate.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sonovate-com/security/sonovate-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Funding
- Payments
- Recruiting
- Staffing Platforms
- Consultancies
- Back Office Automation
- Fintech
- Workforce
---
