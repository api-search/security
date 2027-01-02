---
api_specs:
- filename: aspora-openapi-generated.yml
  format: yaml
  label: Aspora API
  slug: aspora-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspora/openapi/_ae-authored/aspora-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "pki.goog"
  - 0 issue ";"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: true
  domain: aspora.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: frill.co
  spf: true
hosts:
- cert_expires: Feb  8 19:58:00 2027 GMT
  host: www.aspora.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 27 22:58:55 2027 GMT
  host: developers.frill.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: api.frill.co
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Aspora Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aspora, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Aspora
provider_slug: aspora
slug: aspora-domain-security
source_filename: aspora-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aspora.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 19:58:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.frill.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 22:58:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.frill.co\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: aspora.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issue \";\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n- domain: frill.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aspora/security/aspora-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fintech
- Remittances
- Cross-Border Payments
- Money Transfer
- Banking
- Digital Gold
- Consumer Finance
- India
---
