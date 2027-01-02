---
api_specs:
- filename: sensible-io-account-api-openapi.yml
  format: yaml
  label: Sensible Account API
  slug: sensible-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sensible-io/openapi/sensible-io-account-api-openapi.yml
- filename: sensible-io-classify-api-openapi.yml
  format: yaml
  label: Sensible Classify API
  slug: sensible-io-classify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sensible-io/openapi/sensible-io-classify-api-openapi.yml
- filename: sensible-io-configs-api-openapi.yml
  format: yaml
  label: Sensible Configs API
  slug: sensible-io-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sensible-io/openapi/sensible-io-configs-api-openapi.yml
- filename: sensible-io-document-types-api-openapi.yml
  format: yaml
  label: Sensible Document Types API
  slug: sensible-io-document-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sensible-io/openapi/sensible-io-document-types-api-openapi.yml
- filename: sensible-io-documents-api-openapi.yml
  format: yaml
  label: Sensible Documents API
  slug: sensible-io-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sensible-io/openapi/sensible-io-documents-api-openapi.yml
- filename: sensible-io-extract-api-openapi.yml
  format: yaml
  label: Sensible Extract API
  slug: sensible-io-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sensible-io/openapi/sensible-io-extract-api-openapi.yml
- filename: sensible-io-reference-documents-api-openapi.yml
  format: yaml
  label: Sensible Reference Documents API
  slug: sensible-io-reference-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sensible-io/openapi/sensible-io-reference-documents-api-openapi.yml
- filename: sensible-io-upload-api-openapi.yml
  format: yaml
  label: Sensible Upload API
  slug: sensible-io-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sensible-io/openapi/sensible-io-upload-api-openapi.yml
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
  domain: sensible.so
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 11:47:50 2027 GMT
  host: www.sensible.so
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
- cert_expires: Jan 30 09:27:34 2027 GMT
  host: docs.sensible.so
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
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: api.sensible.so
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sensible Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sensible, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sensible
provider_slug: sensible-io
slug: sensible-io-domain-security
source_filename: sensible-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sensible.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 11:47:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.sensible.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 09:27:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sensible.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: sensible.so\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sensible-io/security/sensible-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Document AI
- Intelligent Document Processing
- Extraction
- LLM
- SenseML
- PDF
---
