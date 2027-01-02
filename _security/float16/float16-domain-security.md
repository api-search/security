---
api_specs:
- filename: float16-chat-api-openapi.yml
  format: yaml
  label: Float16 Chat API
  slug: float16-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/float16/openapi/float16-chat-api-openapi.yml
- filename: float16-fact-api-openapi.yml
  format: yaml
  label: Float16 Fact API
  slug: float16-fact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/float16/openapi/float16-fact-api-openapi.yml
- filename: float16-float16-api-api-openapi.yml
  format: yaml
  label: Float16 Float16 API
  slug: float16-float16-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/float16/openapi/float16-float16-api-api-openapi.yml
- filename: float16-ocr-api-openapi.yml
  format: yaml
  label: Float16 Ocr API
  slug: float16-ocr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/float16/openapi/float16-ocr-api-openapi.yml
- filename: float16-task-api-openapi.yml
  format: yaml
  label: Float16 Task API
  slug: float16-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/float16/openapi/float16-task-api-openapi.yml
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
  domain: float16.cloud
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Apr 13 23:59:59 2027 GMT
  host: float16.cloud
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: proxy-instance.float16.cloud
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Float16 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Float16, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Float16
provider_slug: float16
slug: float16-domain-security
source_filename: float16-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: float16.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 13 23:59:59 2027 GMT\n  hsts: false\n- host: proxy-instance.float16.cloud\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: float16.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - apple\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/float16/security/float16-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Cloud
- High Performance Computing
- Artificial Intelligence
---
