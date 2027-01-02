---
api_specs:
- filename: frankfurter-currencies-api-openapi.yml
  format: yaml
  label: Frankfurter Currencies API
  slug: frankfurter-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankfurter/openapi/frankfurter-currencies-api-openapi.yml
- filename: frankfurter-providers-api-openapi.yml
  format: yaml
  label: Frankfurter Providers API
  slug: frankfurter-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankfurter/openapi/frankfurter-providers-api-openapi.yml
- filename: frankfurter-rates-api-openapi.yml
  format: yaml
  label: Frankfurter Rates API
  slug: frankfurter-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankfurter/openapi/frankfurter-rates-api-openapi.yml
- filename: frankfurter-coverage-api-openapi.yml
  format: yaml
  label: Frankfurter Coverage API
  slug: frankfurter-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankfurter/openapi/frankfurter-coverage-api-openapi.yml
- filename: frankfurter-currency-api-openapi.yml
  format: yaml
  label: Frankfurter Currency API
  slug: frankfurter-currency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankfurter/openapi/frankfurter-currency-api-openapi.yml
- filename: frankfurter-rate-api-openapi.yml
  format: yaml
  label: Frankfurter Rate API
  slug: frankfurter-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankfurter/openapi/frankfurter-rate-api-openapi.yml
- filename: frankfurter-current-rates-api-openapi.yml
  format: yaml
  label: Frankfurter Current Rates API
  slug: frankfurter-current-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frankfurter/openapi/frankfurter-current-rates-api-openapi.yml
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
  domain: frankfurter.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 00:42:00 2027 GMT
  host: frankfurter.dev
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
- cert_expires: Feb 18 00:42:00 2027 GMT
  host: api.frankfurter.dev
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Frankfurter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Frankfurter, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Frankfurter
provider_slug: frankfurter
slug: frankfurter-domain-security
source_filename: frankfurter-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: frankfurter.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 00:42:00 2027 GMT\n  hsts: null\n- host: api.frankfurter.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 00:42:00 2027 GMT\n  hsts: false\ndomains:\n- domain: frankfurter.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/frankfurter/security/frankfurter-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Foreign Exchange
- Open Source
- MIT
- Self-Hosted
- Public APIs
- Exchange Rates
---
