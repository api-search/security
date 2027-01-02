---
api_specs:
- filename: picomes-graph-api-openapi.yml
  format: yaml
  label: Picomes Graph API
  slug: picomes-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picomes/openapi/picomes-graph-api-openapi.yml
- filename: picomes-pico-webhooks-api-openapi.yml
  format: yaml
  label: Picomes Pico Webhooks API
  slug: picomes-pico-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picomes/openapi/picomes-pico-webhooks-api-openapi.yml
- filename: picomes-uploads-api-openapi.yml
  format: yaml
  label: Picomes Uploads API
  slug: picomes-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picomes/openapi/picomes-uploads-api-openapi.yml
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
  domain: picomes.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: your-erp-system.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 14 06:04:07 2027 GMT
  host: www.picomes.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar  7 12:24:17 2027 GMT
  host: apidocs.picomes.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: your-erp-system.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Picomes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Picomes, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Picomes
provider_slug: picomes
slug: picomes-domain-security
source_filename: picomes-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.picomes.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 06:04:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apidocs.picomes.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 12:24:17 2027 GMT\n  hsts: false\n- host: your-erp-system.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: picomes.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: your-erp-system.com\n\
  \  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/picomes/security/picomes-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Manufacturing
- MES
- IoT
- Error Proofing
- Software
---
