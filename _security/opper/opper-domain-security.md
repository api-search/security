---
api_specs:
- filename: opper-account-api-openapi.yml
  format: yaml
  label: Opper AI Account API
  slug: opper-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opper/openapi/opper-account-api-openapi.yml
- filename: opper-artifacts-api-openapi.yml
  format: yaml
  label: Opper AI Artifacts API
  slug: opper-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opper/openapi/opper-artifacts-api-openapi.yml
- filename: opper-audio-api-openapi.yml
  format: yaml
  label: Opper AI Audio API
  slug: opper-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opper/openapi/opper-audio-api-openapi.yml
- filename: opper-compatibility-api-openapi.yml
  format: yaml
  label: Opper AI Compatibility API
  slug: opper-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opper/openapi/opper-compatibility-api-openapi.yml
- filename: opper-files-api-openapi.yml
  format: yaml
  label: Opper AI Files API
  slug: opper-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opper/openapi/opper-files-api-openapi.yml
- filename: opper-functions-api-openapi.yml
  format: yaml
  label: Opper AI Functions API
  slug: opper-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opper/openapi/opper-functions-api-openapi.yml
- filename: opper-generations-api-openapi.yml
  format: yaml
  label: Opper AI Generations API
  slug: opper-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opper/openapi/opper-generations-api-openapi.yml
- filename: opper-images-api-openapi.yml
  format: yaml
  label: Opper AI Images API
  slug: opper-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opper/openapi/opper-images-api-openapi.yml
- filename: opper-management-api-openapi.yml
  format: yaml
  label: Opper AI Management API
  slug: opper-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opper/openapi/opper-management-api-openapi.yml
- filename: opper-models-api-openapi.yml
  format: yaml
  label: Opper AI Models API
  slug: opper-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opper/openapi/opper-models-api-openapi.yml
- filename: opper-ocr-api-openapi.yml
  format: yaml
  label: Opper AI OCR API
  slug: opper-ocr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opper/openapi/opper-ocr-api-openapi.yml
- filename: opper-rerank-api-openapi.yml
  format: yaml
  label: Opper AI Rerank API
  slug: opper-rerank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opper/openapi/opper-rerank-api-openapi.yml
- filename: opper-roundtable-api-openapi.yml
  format: yaml
  label: Opper AI Roundtable API
  slug: opper-roundtable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opper/openapi/opper-roundtable-api-openapi.yml
- filename: opper-spans-api-openapi.yml
  format: yaml
  label: Opper AI Spans API
  slug: opper-spans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opper/openapi/opper-spans-api-openapi.yml
- filename: opper-system-api-openapi.yml
  format: yaml
  label: Opper AI System API
  slug: opper-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opper/openapi/opper-system-api-openapi.yml
- filename: opper-tools-api-openapi.yml
  format: yaml
  label: Opper AI Tools API
  slug: opper-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opper/openapi/opper-tools-api-openapi.yml
- filename: opper-traces-api-openapi.yml
  format: yaml
  label: Opper AI Traces API
  slug: opper-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opper/openapi/opper-traces-api-openapi.yml
- filename: opper-user-delegation-api-openapi.yml
  format: yaml
  label: Opper AI User delegation API
  slug: opper-user-delegation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opper/openapi/opper-user-delegation-api-openapi.yml
- filename: opper-videos-api-openapi.yml
  format: yaml
  label: Opper AI Videos API
  slug: opper-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opper/openapi/opper-videos-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: opper.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: opper.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 00:00:35 2027 GMT
  host: docs.opper.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jun  7 00:23:00 2027 GMT
  host: api.opper.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Opper AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Opper AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Opper AI
provider_slug: opper
slug: opper-domain-security
source_filename: opper-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opper.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.opper.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 00:00:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.opper.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  7 00:23:00 2027 GMT\n  hsts: null\ndomains:\n- domain: opper.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opper/security/opper-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Gateways
- European
- OpenAI-Compatible
- GDPR
---
