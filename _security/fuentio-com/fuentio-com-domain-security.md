---
api_specs:
- filename: fuentio-com-companies-api-openapi.yml
  format: yaml
  label: Fuentio Companies API
  slug: fuentio-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-companies-api-openapi.yml
- filename: fuentio-com-coverage-api-openapi.yml
  format: yaml
  label: Fuentio Coverage API
  slug: fuentio-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-coverage-api-openapi.yml
- filename: fuentio-com-discovery-api-openapi.yml
  format: yaml
  label: Fuentio Discovery API
  slug: fuentio-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-discovery-api-openapi.yml
- filename: fuentio-com-exports-api-openapi.yml
  format: yaml
  label: Fuentio Exports API
  slug: fuentio-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-exports-api-openapi.yml
- filename: fuentio-com-graph-api-openapi.yml
  format: yaml
  label: Fuentio Graph API
  slug: fuentio-com-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-graph-api-openapi.yml
- filename: fuentio-com-health-api-openapi.yml
  format: yaml
  label: Fuentio Health API
  slug: fuentio-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-health-api-openapi.yml
- filename: fuentio-com-issues-api-openapi.yml
  format: yaml
  label: Fuentio Issues API
  slug: fuentio-com-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-issues-api-openapi.yml
- filename: fuentio-com-keys-api-openapi.yml
  format: yaml
  label: Fuentio Keys API
  slug: fuentio-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-keys-api-openapi.yml
- filename: fuentio-com-proof-api-openapi.yml
  format: yaml
  label: Fuentio Proof API
  slug: fuentio-com-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-proof-api-openapi.yml
- filename: fuentio-com-resolve-api-openapi.yml
  format: yaml
  label: Fuentio Resolve API
  slug: fuentio-com-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-resolve-api-openapi.yml
- filename: fuentio-com-screening-api-openapi.yml
  format: yaml
  label: Fuentio Screening API
  slug: fuentio-com-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-screening-api-openapi.yml
- filename: fuentio-com-supplier-check-api-openapi.yml
  format: yaml
  label: Fuentio supplier check API
  slug: fuentio-com-supplier-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-supplier-check-api-openapi.yml
- filename: fuentio-com-verification-api-openapi.yml
  format: yaml
  label: Fuentio Verification API
  slug: fuentio-com-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-verification-api-openapi.yml
- filename: fuentio-com-watches-api-openapi.yml
  format: yaml
  label: Fuentio Watches API
  slug: fuentio-com-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuentio-com/openapi/fuentio-com-watches-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fuentio.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 17:49:35 2027 GMT
  host: fuentio.com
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
- cert_expires: Mar  4 16:39:12 2027 GMT
  host: api.fuentio.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fuentio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fuentio, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Fuentio
provider_slug: fuentio-com
slug: fuentio-com-domain-security
source_filename: fuentio-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fuentio.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 17:49:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.fuentio.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 16:39:12 2027 GMT\n  hsts: null\ndomains:\n- domain: fuentio.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fuentio-com/security/fuentio-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- KYB
- Company Verification
- Compliance
- Onboarding
- Procurement
---
