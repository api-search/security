---
api_specs:
- filename: predoc-authentication-api-openapi.yml
  format: yaml
  label: Predoc Authentication API
  slug: predoc-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predoc/openapi/predoc-authentication-api-openapi.yml
- filename: predoc-documents-api-openapi.yml
  format: yaml
  label: Predoc Documents API
  slug: predoc-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predoc/openapi/predoc-documents-api-openapi.yml
- filename: predoc-events-api-openapi.yml
  format: yaml
  label: Predoc Events API
  slug: predoc-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predoc/openapi/predoc-events-api-openapi.yml
- filename: predoc-patient-api-openapi.yml
  format: yaml
  label: Predoc Patient API
  slug: predoc-patient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predoc/openapi/predoc-patient-api-openapi.yml
- filename: predoc-record-request-api-openapi.yml
  format: yaml
  label: Predoc Record Request API
  slug: predoc-record-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predoc/openapi/predoc-record-request-api-openapi.yml
- filename: predoc-record-upload-api-openapi.yml
  format: yaml
  label: Predoc Record Upload API
  slug: predoc-record-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predoc/openapi/predoc-record-upload-api-openapi.yml
- filename: predoc-retrieval-api-openapi.yml
  format: yaml
  label: Predoc Retrieval API
  slug: predoc-retrieval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predoc/openapi/predoc-retrieval-api-openapi.yml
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
  domain: predoc.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - openai
hosts:
- cert_expires: Jan 20 18:24:46 2027 GMT
  host: www.predoc.ai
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
- cert_expires: Feb 28 02:06:50 2027 GMT
  host: docs.predoc.ai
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
- cert_expires: Jun 29 10:28:13 2027 GMT
  host: partner-sandbox.predoc.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Predoc Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Predoc, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Predoc
provider_slug: predoc
slug: predoc-domain-security
source_filename: predoc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.predoc.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 18:24:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.predoc.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 02:06:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: partner-sandbox.predoc.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 10:28:13 2027 GMT\n  hsts: null\ndomains:\n- domain: predoc.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n\
  \  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/predoc/security/predoc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Medical Records
- Health Information Exchange
- FHIR
- Clinical Data
- Artificial Intelligence
- Interoperability
- EHR Integration
- Webhook
- Clinical Research
---
