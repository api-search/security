---
api_specs:
- filename: overview
  format: yaml
  label: 10x Banking Platform API
  slug: 10x-banking-platform-api
  spec_type: Postman
  url: https://www.postman.com/openbanking10x/10x-banking-public-workspace/overview
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 10xbanking.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - postman
hosts:
- cert_expires: Feb 10 18:48:59 2027 GMT
  host: www.10xbanking.com
  hsts: true
  hsts_max_age: 3628800
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  3 17:26:09 2027 GMT
  host: docs.10xbanking.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 23 23:59:59 2027 GMT
  host: api.sandbox.10xbanking.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: 10x Banking Technology Services Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 10x Banking Technology Services, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: 10x Banking Technology Services
provider_slug: 10x-banking-technology-services
slug: 10x-banking-technology-services-domain-security
source_filename: 10x-banking-technology-services-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.10xbanking.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 18:48:59 2027 GMT\n  hsts: true\n  hsts_max_age: 3628800\n- host: docs.10xbanking.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 17:26:09 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.sandbox.10xbanking.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 23 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: 10xbanking.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n\
  \  - microsoft\n  - miro\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/10x-banking-technology-services/security/10x-banking-technology-services-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Financial Services
- Banking
- Core Banking
- Cloud-Native
- Banking as a Service
- Embedded Finance
- Payments
- Lending
- Deposits
- Cards
- Event-Driven
- United Kingdom
- Software-as-a-Service
- Fintech
---
