---
api_specs:
- filename: sortance-account-api-openapi.yml
  format: yaml
  label: Sortance Account API
  slug: sortance-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sortance/openapi/sortance-account-api-openapi.yml
- filename: sortance-address-rules-api-openapi.yml
  format: yaml
  label: Sortance Address rules API
  slug: sortance-address-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sortance/openapi/sortance-address-rules-api-openapi.yml
- filename: sortance-bulk-api-openapi.yml
  format: yaml
  label: Sortance Bulk API
  slug: sortance-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sortance/openapi/sortance-bulk-api-openapi.yml
- filename: sortance-domain-rules-api-openapi.yml
  format: yaml
  label: Sortance Domain rules API
  slug: sortance-domain-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sortance/openapi/sortance-domain-rules-api-openapi.yml
- filename: sortance-feedback-api-openapi.yml
  format: yaml
  label: Sortance Feedback API
  slug: sortance-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sortance/openapi/sortance-feedback-api-openapi.yml
- filename: sortance-health-api-openapi.yml
  format: yaml
  label: Sortance Health API
  slug: sortance-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sortance/openapi/sortance-health-api-openapi.yml
- filename: sortance-identity-router-api-openapi.yml
  format: yaml
  label: Sortance Identity router API
  slug: sortance-identity-router-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sortance/openapi/sortance-identity-router-api-openapi.yml
- filename: sortance-verification-api-openapi.yml
  format: yaml
  label: Sortance Verification API
  slug: sortance-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sortance/openapi/sortance-verification-api-openapi.yml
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
  domain: sortance.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 10:03:27 2027 GMT
  host: sortance.com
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
- cert_expires: Jan 28 10:03:27 2027 GMT
  host: api.sortance.com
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
name: Sortance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sortance, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Sortance
provider_slug: sortance
slug: sortance-domain-security
source_filename: sortance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sortance.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 10:03:27 2027 GMT\n  hsts: false\n- host: api.sortance.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 10:03:27 2027 GMT\n  hsts: null\ndomains:\n- domain: sortance.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sortance/security/sortance-domain-security.yml
summary_line: TLSv1.3
tags:
- Email Verification
- Routing
- Data Enrichment
- Software-as-a-Service
---
