---
api_specs:
- filename: earningscalls-dev-companies-api-openapi.yml
  format: yaml
  label: earningscalls-dev Companies API
  slug: earningscalls-dev-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-companies-api-openapi.yml
- filename: earningscalls-dev-earnings-api-openapi.yml
  format: yaml
  label: earningscalls-dev Earnings API
  slug: earningscalls-dev-earnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-earnings-api-openapi.yml
- filename: earningscalls-dev-exports-api-openapi.yml
  format: yaml
  label: earningscalls-dev Exports API
  slug: earningscalls-dev-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-exports-api-openapi.yml
- filename: earningscalls-dev-issuers-api-openapi.yml
  format: yaml
  label: earningscalls-dev Issuers API
  slug: earningscalls-dev-issuers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-issuers-api-openapi.yml
- filename: earningscalls-dev-metadata-api-openapi.yml
  format: yaml
  label: earningscalls-dev Metadata API
  slug: earningscalls-dev-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-metadata-api-openapi.yml
- filename: earningscalls-dev-search-api-openapi.yml
  format: yaml
  label: earningscalls-dev Search API
  slug: earningscalls-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-search-api-openapi.yml
- filename: earningscalls-dev-speakers-api-openapi.yml
  format: yaml
  label: earningscalls-dev Speakers API
  slug: earningscalls-dev-speakers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-speakers-api-openapi.yml
- filename: earningscalls-dev-transcripts-api-openapi.yml
  format: yaml
  label: earningscalls-dev Transcripts API
  slug: earningscalls-dev-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-transcripts-api-openapi.yml
- filename: earningscalls-dev-webhooks-api-openapi.yml
  format: yaml
  label: earningscalls-dev Webhooks API
  slug: earningscalls-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earningscalls-dev/openapi/earningscalls-dev-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: mcp.earningscalls.dev
    published: true
  dnssec: true
  dnssec_validated: true
  domain: earningscalls.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb 15 09:30:50 2027 GMT
  host: earningscalls.dev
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
name: earningscalls-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for earningscalls-dev, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: earningscalls-dev
provider_slug: earningscalls-dev
slug: earningscalls-dev-domain-security
source_filename: earningscalls-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: earningscalls.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 09:30:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: earningscalls.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: mcp.earningscalls.dev\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/earningscalls-dev/security/earningscalls-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Finance
- Data
- Transcripts
- Earnings Calls
---
