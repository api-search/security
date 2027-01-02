---
api_specs:
- filename: operatornest-com-models-api-openapi.yml
  format: yaml
  label: OperatorNest Models API
  slug: operatornest-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/operatornest-com/openapi/operatornest-com-models-api-openapi.yml
- filename: operatornest-com-tools-api-openapi.yml
  format: yaml
  label: OperatorNest Tools API
  slug: operatornest-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/operatornest-com/openapi/operatornest-com-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: operatornest.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 11:53:56 2027 GMT
  host: operatornest.com
  hsts: true
  hsts_max_age: 15552000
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
name: OperatorNest Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OperatorNest, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: OperatorNest
provider_slug: operatornest-com
slug: operatornest-com-domain-security
source_filename: operatornest-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: operatornest.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 11:53:56 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: operatornest.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/operatornest-com/security/operatornest-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Automation
- Software-as-a-Service
- Productivity
- Operator Nest
---
