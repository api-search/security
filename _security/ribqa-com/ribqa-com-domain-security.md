---
api_specs:
- filename: ribqa-com-admin-api-openapi.yml
  format: yaml
  label: Sentinel Aleph Admin API
  slug: ribqa-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribqa-com/openapi/ribqa-com-admin-api-openapi.yml
- filename: ribqa-com-auth-api-openapi.yml
  format: yaml
  label: Sentinel Aleph Auth API
  slug: ribqa-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribqa-com/openapi/ribqa-com-auth-api-openapi.yml
- filename: ribqa-com-billing-api-openapi.yml
  format: yaml
  label: Sentinel Aleph Billing API
  slug: ribqa-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribqa-com/openapi/ribqa-com-billing-api-openapi.yml
- filename: ribqa-com-health-api-openapi.yml
  format: yaml
  label: Sentinel Aleph Health API
  slug: ribqa-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribqa-com/openapi/ribqa-com-health-api-openapi.yml
- filename: ribqa-com-market-api-openapi.yml
  format: yaml
  label: Sentinel Aleph Market API
  slug: ribqa-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribqa-com/openapi/ribqa-com-market-api-openapi.yml
- filename: ribqa-com-ml-api-openapi.yml
  format: yaml
  label: Sentinel Aleph ML API
  slug: ribqa-com-ml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribqa-com/openapi/ribqa-com-ml-api-openapi.yml
- filename: ribqa-com-preferences-api-openapi.yml
  format: yaml
  label: Sentinel Aleph Preferences API
  slug: ribqa-com-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribqa-com/openapi/ribqa-com-preferences-api-openapi.yml
- filename: ribqa-com-scanner-api-openapi.yml
  format: yaml
  label: Sentinel Aleph Scanner API
  slug: ribqa-com-scanner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribqa-com/openapi/ribqa-com-scanner-api-openapi.yml
- filename: ribqa-com-signals-api-openapi.yml
  format: yaml
  label: Sentinel Aleph Signals API
  slug: ribqa-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribqa-com/openapi/ribqa-com-signals-api-openapi.yml
- filename: ribqa-com-strategies-api-openapi.yml
  format: yaml
  label: Sentinel Aleph Strategies API
  slug: ribqa-com-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribqa-com/openapi/ribqa-com-strategies-api-openapi.yml
- filename: ribqa-com-stream-api-openapi.yml
  format: yaml
  label: Sentinel Aleph Stream API
  slug: ribqa-com-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ribqa-com/openapi/ribqa-com-stream-api-openapi.yml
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
  domain: ribqa.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 03:05:02 2027 GMT
  host: ribqa.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sentinel Aleph Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sentinel Aleph, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sentinel Aleph
provider_slug: ribqa-com
slug: ribqa-com-domain-security
source_filename: ribqa-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ribqa.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 03:05:02 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: ribqa.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ribqa-com/security/ribqa-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Market Intelligence
- Trading Tools
- Open Source
---
