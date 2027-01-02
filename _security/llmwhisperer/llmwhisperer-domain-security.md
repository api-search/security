---
api_specs:
- filename: llmwhisperer-extraction-api-openapi.yml
  format: yaml
  label: LLMWhisperer Extraction API
  slug: llmwhisperer-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llmwhisperer/openapi/llmwhisperer-extraction-api-openapi.yml
- filename: llmwhisperer-highlights-api-openapi.yml
  format: yaml
  label: LLMWhisperer Highlights API
  slug: llmwhisperer-highlights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llmwhisperer/openapi/llmwhisperer-highlights-api-openapi.yml
- filename: llmwhisperer-retrieve-api-openapi.yml
  format: yaml
  label: LLMWhisperer Retrieve API
  slug: llmwhisperer-retrieve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llmwhisperer/openapi/llmwhisperer-retrieve-api-openapi.yml
- filename: llmwhisperer-status-api-openapi.yml
  format: yaml
  label: LLMWhisperer Status API
  slug: llmwhisperer-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llmwhisperer/openapi/llmwhisperer-status-api-openapi.yml
- filename: llmwhisperer-webhooks-api-openapi.yml
  format: yaml
  label: LLMWhisperer Webhooks API
  slug: llmwhisperer-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llmwhisperer/openapi/llmwhisperer-webhooks-api-openapi.yml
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
  domain: unstract.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 21 18:29:03 2027 GMT
  host: unstract.com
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
- cert_expires: Feb  2 10:06:31 2027 GMT
  host: docs.unstract.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 11:50:12 2027 GMT
  host: llmwhisperer-api.us-central.unstract.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LLMWhisperer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LLMWhisperer, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: LLMWhisperer
provider_slug: llmwhisperer
slug: llmwhisperer-domain-security
source_filename: llmwhisperer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unstract.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 18:29:03 2027 GMT\n  hsts: false\n- host: docs.unstract.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 10:06:31 2027 GMT\n  hsts: false\n- host: llmwhisperer-api.us-central.unstract.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 11:50:12 2027 GMT\n  hsts: null\ndomains:\n- domain: unstract.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/llmwhisperer/security/llmwhisperer-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- LLM
- Document Extraction
- OCR
- Text Extraction
---
