---
api_specs:
- filename: goldandsilvercompany-com-etat-api-openapi.yml
  format: yaml
  label: Gold & Silver Company Etat API
  slug: goldandsilvercompany-com-etat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goldandsilvercompany-com/openapi/goldandsilvercompany-com-etat-api-openapi.yml
- filename: goldandsilvercompany-com-questions-api-openapi.yml
  format: yaml
  label: Gold & Silver Company Questions API
  slug: goldandsilvercompany-com-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goldandsilvercompany-com/openapi/goldandsilvercompany-com-questions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: goldandsilvercompany.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 03:28:59 2027 GMT
  host: goldandsilvercompany.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 19 03:28:59 2027 GMT
  host: ask.goldandsilvercompany.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Gold & Silver Company Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gold & Silver Company, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Gold & Silver Company
provider_slug: goldandsilvercompany-com
slug: goldandsilvercompany-com-domain-security
source_filename: goldandsilvercompany-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: goldandsilvercompany.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 03:28:59 2027 GMT\n  hsts: null\n- host: ask.goldandsilvercompany.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 03:28:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: goldandsilvercompany.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/goldandsilvercompany-com/security/goldandsilvercompany-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Gold
- Silver
- Precious Metals
- Belgium
- Finance
---
