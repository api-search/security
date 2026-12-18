---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: havenservicing.com
  spf: true
hosts:
- cert_expires: Jan 21 04:03:45 2027 GMT
  host: www.havenservicing.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Haven Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Haven, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Haven
provider_slug: havenservicing-com
slug: havenservicing-com-domain-security
source_filename: havenservicing-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.havenservicing.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 04:03:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: havenservicing.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/havenservicing-com/security/havenservicing-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Mortgage Servicing
- Mortgage Lending
- Homeowners
- Borrower Engagement
- Customer Retention
- Fintech
- Real Estate
---
