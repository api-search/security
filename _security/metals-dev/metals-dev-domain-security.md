---
api_specs:
- filename: metals-dev-account-api-openapi.yml
  format: yaml
  label: Metals.Dev Account API
  slug: metals-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metals-dev/openapi/metals-dev-account-api-openapi.yml
- filename: metals-dev-authority-api-openapi.yml
  format: yaml
  label: Metals.Dev Authority API
  slug: metals-dev-authority-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metals-dev/openapi/metals-dev-authority-api-openapi.yml
- filename: metals-dev-currency-api-openapi.yml
  format: yaml
  label: Metals.Dev Currency API
  slug: metals-dev-currency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metals-dev/openapi/metals-dev-currency-api-openapi.yml
- filename: metals-dev-rates-api-openapi.yml
  format: yaml
  label: Metals.Dev Rates API
  slug: metals-dev-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metals-dev/openapi/metals-dev-rates-api-openapi.yml
- filename: metals-dev-spot-prices-api-openapi.yml
  format: yaml
  label: Metals.Dev Spot Prices API
  slug: metals-dev-spot-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metals-dev/openapi/metals-dev-spot-prices-api-openapi.yml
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
  domain: metals.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 27 11:31:15 2027 GMT
  host: www.metals.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 23:28:29 2027 GMT
  host: metals.dev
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
- cert_expires: Mar 10 10:27:30 2027 GMT
  host: api.metals.dev
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Metals.Dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Metals.Dev, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Metals.Dev
provider_slug: metals-dev
slug: metals-dev-domain-security
source_filename: metals-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.metals.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 11:31:15 2027 GMT\n  hsts: false\n- host: metals.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:28:29 2027 GMT\n  hsts: false\n- host: api.metals.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 10:27:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: metals.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/metals-dev/security/metals-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Financial Data
- Gold
- Precious Metals
- Silver
- Spot Prices
---
