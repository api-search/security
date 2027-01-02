---
api_specs:
- filename: verisgov-com-account-api-openapi.yml
  format: yaml
  label: VerisGov Account API
  slug: verisgov-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-account-api-openapi.yml
- filename: verisgov-com-admin-api-openapi.yml
  format: yaml
  label: VerisGov Admin API
  slug: verisgov-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-admin-api-openapi.yml
- filename: verisgov-com-billing-api-openapi.yml
  format: yaml
  label: VerisGov Billing API
  slug: verisgov-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-billing-api-openapi.yml
- filename: verisgov-com-catalog-api-openapi.yml
  format: yaml
  label: VerisGov Catalog API
  slug: verisgov-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-catalog-api-openapi.yml
- filename: verisgov-com-changes-api-openapi.yml
  format: yaml
  label: VerisGov Changes API
  slug: verisgov-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-changes-api-openapi.yml
- filename: verisgov-com-deadlines-api-openapi.yml
  format: yaml
  label: VerisGov Deadlines API
  slug: verisgov-com-deadlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-deadlines-api-openapi.yml
- filename: verisgov-com-freshness-api-openapi.yml
  format: yaml
  label: VerisGov Freshness API
  slug: verisgov-com-freshness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-freshness-api-openapi.yml
- filename: verisgov-com-landscape-api-openapi.yml
  format: yaml
  label: VerisGov Landscape API
  slug: verisgov-com-landscape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-landscape-api-openapi.yml
- filename: verisgov-com-rhtp-api-openapi.yml
  format: yaml
  label: VerisGov Rhtp API
  slug: verisgov-com-rhtp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-rhtp-api-openapi.yml
- filename: verisgov-com-rollup-api-openapi.yml
  format: yaml
  label: VerisGov Rollup API
  slug: verisgov-com-rollup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-rollup-api-openapi.yml
- filename: verisgov-com-search-api-openapi.yml
  format: yaml
  label: VerisGov Search API
  slug: verisgov-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-search-api-openapi.yml
- filename: verisgov-com-status-api-openapi.yml
  format: yaml
  label: VerisGov Status API
  slug: verisgov-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-status-api-openapi.yml
- filename: verisgov-com-verify-api-openapi.yml
  format: yaml
  label: VerisGov Verify API
  slug: verisgov-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisgov-com/openapi/verisgov-com-verify-api-openapi.yml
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
  domain: verisgov.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  4 20:04:26 2027 GMT
  host: verisgov.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 21 21:46:21 2027 GMT
  host: www.verisgov.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar  4 20:04:26 2027 GMT
  host: api.verisgov.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: VerisGov Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VerisGov, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: VerisGov
provider_slug: verisgov-com
slug: verisgov-com-domain-security
source_filename: verisgov-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: verisgov.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 20:04:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.verisgov.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 21:46:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.verisgov.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 20:04:26 2027 GMT\n  hsts: null\ndomains:\n- domain: verisgov.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\
  \ []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/verisgov-com/security/verisgov-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Government
- Data
- Intelligence
- Public Sector
- Veris Gov
---
