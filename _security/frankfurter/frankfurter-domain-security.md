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
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: frankfurter.dev
  spf: true
hosts:
- cert_expires: Feb 18 00:42:00 2027 GMT
  host: frankfurter.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 18 00:42:00 2027 GMT
  host: api.frankfurter.dev
  hsts: false
  https: true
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
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: frankfurter.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 00:42:00 2027 GMT\n  hsts: false\n- host: api.frankfurter.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 00:42:00 2027 GMT\n  hsts: false\ndomains:\n- domain: frankfurter.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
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
