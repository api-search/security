---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: untangled.co.uk
  spf: true
hosts:
- cert_expires: Mar  2 12:42:14 2027 GMT
  host: untangled.co.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ampla Finance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ampla Finance, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ampla Finance
provider_slug: ampla-finance
slug: ampla-finance-domain-security
source_filename: ampla-finance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: untangled.co.uk\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 12:42:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: untangled.co.uk\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ampla-finance/security/ampla-finance-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Financial Services
- Lending
- Loans
- Probate
- Inheritance
- Divorce Finance
- United Kingdom
---
