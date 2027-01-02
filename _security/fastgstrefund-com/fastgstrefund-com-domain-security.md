---
api_specs:
- filename: fastgstrefund-com-checklist-api-openapi.yml
  format: yaml
  label: Fast GST Refund Checklist API
  slug: fastgstrefund-com-checklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastgstrefund-com/openapi/fastgstrefund-com-checklist-api-openapi.yml
- filename: fastgstrefund-com-generator-files-api-openapi.yml
  format: yaml
  label: Fast GST Refund Generator Files API
  slug: fastgstrefund-com-generator-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastgstrefund-com/openapi/fastgstrefund-com-generator-files-api-openapi.yml
- filename: fastgstrefund-com-generators-api-openapi.yml
  format: yaml
  label: Fast GST Refund Generators API
  slug: fastgstrefund-com-generators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastgstrefund-com/openapi/fastgstrefund-com-generators-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: fastgstrefund.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 00:02:20 2027 GMT
  host: fastgstrefund.com
  hsts: false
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fast GST Refund Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fast GST Refund, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Fast GST Refund
provider_slug: fastgstrefund-com
slug: fastgstrefund-com-domain-security
source_filename: fastgstrefund-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fastgstrefund.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 00:02:20 2027 GMT\n  hsts: false\ndomains:\n- domain: fastgstrefund.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fastgstrefund-com/security/fastgstrefund-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- GST
- Refund
- JSON
- Export
- India
---
