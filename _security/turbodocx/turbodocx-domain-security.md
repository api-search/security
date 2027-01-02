---
api_specs:
- filename: turbodocx-deliverable-api-openapi.yml
  format: yaml
  label: TurboDocx Deliverable API
  slug: turbodocx-deliverable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbodocx/openapi/turbodocx-deliverable-api-openapi.yml
- filename: turbodocx-tag-api-openapi.yml
  format: yaml
  label: TurboDocx Tag API
  slug: turbodocx-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbodocx/openapi/turbodocx-tag-api-openapi.yml
- filename: turbodocx-template-api-openapi.yml
  format: yaml
  label: TurboDocx Template API
  slug: turbodocx-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbodocx/openapi/turbodocx-template-api-openapi.yml
- filename: turbodocx-webhooks-api-openapi.yml
  format: yaml
  label: TurboDocx Webhooks API
  slug: turbodocx-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbodocx/openapi/turbodocx-webhooks-api-openapi.yml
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
  domain: turbodocx.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - hubspot
  - microsoft
  - zoom
hosts:
- cert_expires: Feb 11 07:08:46 2027 GMT
  host: www.turbodocx.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 27 23:07:54 2027 GMT
  host: docs.turbodocx.com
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
- cert_expires: Feb 10 23:59:59 2027 GMT
  host: api.turbodocx.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TurboDocx Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TurboDocx, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: TurboDocx
provider_slug: turbodocx
slug: turbodocx-domain-security
source_filename: turbodocx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.turbodocx.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 07:08:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.turbodocx.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 23:07:54 2027 GMT\n  hsts: false\n- host: api.turbodocx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: turbodocx.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - hubspot\n  - microsoft\n  - zoom\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/turbodocx/security/turbodocx-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Document Automation
- E-Signature
- Artificial Intelligence
- Integration
- Software-as-a-Service
---
