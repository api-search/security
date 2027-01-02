---
api_specs:
- filename: inkit-batches-api-openapi.yml
  format: yaml
  label: Inkit Batches API
  slug: inkit-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inkit/openapi/inkit-batches-api-openapi.yml
- filename: inkit-documents-api-openapi.yml
  format: yaml
  label: Inkit Documents API
  slug: inkit-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inkit/openapi/inkit-documents-api-openapi.yml
- filename: inkit-folders-api-openapi.yml
  format: yaml
  label: Inkit Folders API
  slug: inkit-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inkit/openapi/inkit-folders-api-openapi.yml
- filename: inkit-renders-api-openapi.yml
  format: yaml
  label: Inkit Renders API
  slug: inkit-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inkit/openapi/inkit-renders-api-openapi.yml
- filename: inkit-templates-api-openapi.yml
  format: yaml
  label: Inkit Templates API
  slug: inkit-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inkit/openapi/inkit-templates-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: inkit.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - hubspot
  - microsoft
  - notion
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Mar  6 08:37:30 2027 GMT
  host: www.inkit.com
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
- cert_expires: Jan 28 14:15:08 2027 GMT
  host: docs.inkit.com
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
- cert_expires: Mar 16 20:46:19 2027 GMT
  host: api.inkit.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Inkit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Inkit, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Inkit
provider_slug: inkit
slug: inkit-domain-security
source_filename: inkit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.inkit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 08:37:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.inkit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 14:15:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.inkit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 20:46:19 2027 GMT\n  hsts: null\ndomains:\n- domain: inkit.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - apple\n  - google\n  - hubspot\n  - microsoft\n  - notion\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inkit/security/inkit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Document Generation
- PDF
- Templates
- Digital Signature
- Workflows
- Document Management
- Secure Documents
- Compliance
- HIPAA
- Enterprise
---
