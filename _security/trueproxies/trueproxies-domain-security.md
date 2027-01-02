---
api_specs:
- filename: trueproxies-analytics-api-openapi.yml
  format: yaml
  label: TrueProxies Analytics API
  slug: trueproxies-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trueproxies/openapi/trueproxies-analytics-api-openapi.yml
- filename: trueproxies-catalog-api-openapi.yml
  format: yaml
  label: TrueProxies Catalog API
  slug: trueproxies-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trueproxies/openapi/trueproxies-catalog-api-openapi.yml
- filename: trueproxies-invoices-api-openapi.yml
  format: yaml
  label: TrueProxies Invoices API
  slug: trueproxies-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trueproxies/openapi/trueproxies-invoices-api-openapi.yml
- filename: trueproxies-me-api-openapi.yml
  format: yaml
  label: TrueProxies Me API
  slug: trueproxies-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trueproxies/openapi/trueproxies-me-api-openapi.yml
- filename: trueproxies-services-api-openapi.yml
  format: yaml
  label: TrueProxies Services API
  slug: trueproxies-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trueproxies/openapi/trueproxies-services-api-openapi.yml
- filename: trueproxies-locations-api-openapi.yml
  format: yaml
  label: TrueProxies Locations API
  slug: trueproxies-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trueproxies/openapi/trueproxies-locations-api-openapi.yml
- filename: trueproxies-reseller-api-openapi.yml
  format: yaml
  label: TrueProxies Reseller API
  slug: trueproxies-reseller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trueproxies/openapi/trueproxies-reseller-api-openapi.yml
- filename: trueproxies-saved-card-api-openapi.yml
  format: yaml
  label: TrueProxies Saved Card API
  slug: trueproxies-saved-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trueproxies/openapi/trueproxies-saved-card-api-openapi.yml
- filename: trueproxies-wallet-api-openapi.yml
  format: yaml
  label: TrueProxies Wallet API
  slug: trueproxies-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trueproxies/openapi/trueproxies-wallet-api-openapi.yml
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
  domain: trueproxies.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 03:16:31 2027 GMT
  host: trueproxies.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 03:16:31 2027 GMT
  host: docs.trueproxies.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 15 20:09:05 2027 GMT
  host: api.trueproxies.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TrueProxies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TrueProxies, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TrueProxies
provider_slug: trueproxies
slug: trueproxies-domain-security
source_filename: trueproxies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trueproxies.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 03:16:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.trueproxies.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 03:16:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.trueproxies.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 20:09:05 2027 GMT\n  hsts: null\ndomains:\n- domain: trueproxies.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trueproxies/security/trueproxies-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Proxies
- Residential Proxies
- ISP Proxies
- Mobile Proxies
- Web Scraping
- Networking
- IPv6
- SOCKS5
- Data Collection
---
