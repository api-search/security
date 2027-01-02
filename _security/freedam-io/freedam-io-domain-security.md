---
api_specs:
- filename: freedam-io-asset-api-openapi.yml
  format: yaml
  label: Freedam Asset API
  slug: freedam-io-asset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-asset-api-openapi.yml
- filename: freedam-io-assetembed-api-openapi.yml
  format: yaml
  label: Freedam Asset Embed API
  slug: freedam-io-assetembed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-assetembed-api-openapi.yml
- filename: freedam-io-collection-api-openapi.yml
  format: yaml
  label: Freedam Collection API
  slug: freedam-io-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-collection-api-openapi.yml
- filename: freedam-io-consent-api-openapi.yml
  format: yaml
  label: Freedam Consent API
  slug: freedam-io-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-consent-api-openapi.yml
- filename: freedam-io-metadata-api-openapi.yml
  format: yaml
  label: Freedam Metadata API
  slug: freedam-io-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-metadata-api-openapi.yml
- filename: freedam-io-operation-api-openapi.yml
  format: yaml
  label: Freedam Operation API
  slug: freedam-io-operation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-operation-api-openapi.yml
- filename: freedam-io-publication-api-openapi.yml
  format: yaml
  label: Freedam Publication API
  slug: freedam-io-publication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-publication-api-openapi.yml
- filename: freedam-io-share-api-openapi.yml
  format: yaml
  label: Freedam Share API
  slug: freedam-io-share-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-share-api-openapi.yml
- filename: freedam-io-suggestion-api-openapi.yml
  format: yaml
  label: Freedam Suggestion API
  slug: freedam-io-suggestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-suggestion-api-openapi.yml
- filename: freedam-io-upload-api-openapi.yml
  format: yaml
  label: Freedam Upload API
  slug: freedam-io-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-upload-api-openapi.yml
- filename: freedam-io-usage-api-openapi.yml
  format: yaml
  label: Freedam Usage API
  slug: freedam-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-usage-api-openapi.yml
- filename: freedam-io-user-api-openapi.yml
  format: yaml
  label: Freedam User API
  slug: freedam-io-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-user-api-openapi.yml
- filename: freedam-io-webhook-api-openapi.yml
  format: yaml
  label: Freedam Webhook API
  slug: freedam-io-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-webhook-api-openapi.yml
- filename: freedam-io-api-token-api-openapi.yml
  format: yaml
  label: Freedam API Token API
  slug: freedam-io-api-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-api-token-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: freedam.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 07:39:36 2027 GMT
  host: freedam.io
  hsts: true
  hsts_max_age: 31536000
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
name: Freedam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Freedam, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Freedam
provider_slug: freedam-io
slug: freedam-io-domain-security
source_filename: freedam-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: freedam.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 07:39:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: freedam.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/freedam-io/security/freedam-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Digital Asset Management
- Brand Management
- Media Management
- MCP
- Webhook
- Content Credentials
---
