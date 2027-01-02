---
api_specs:
- filename: kossinlabs-com-auctions-api-openapi.yml
  format: yaml
  label: Kossin Labs Auctions API
  slug: kossinlabs-com-auctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kossinlabs-com/openapi/kossinlabs-com-auctions-api-openapi.yml
- filename: kossinlabs-com-health-api-openapi.yml
  format: yaml
  label: Kossin Labs Health API
  slug: kossinlabs-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kossinlabs-com/openapi/kossinlabs-com-health-api-openapi.yml
- filename: kossinlabs-com-keys-api-openapi.yml
  format: yaml
  label: Kossin Labs Keys API
  slug: kossinlabs-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kossinlabs-com/openapi/kossinlabs-com-keys-api-openapi.yml
- filename: kossinlabs-com-latest-api-openapi.yml
  format: yaml
  label: Kossin Labs Latest API
  slug: kossinlabs-com-latest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kossinlabs-com/openapi/kossinlabs-com-latest-api-openapi.yml
- filename: kossinlabs-com-prices-api-openapi.yml
  format: yaml
  label: Kossin Labs Prices API
  slug: kossinlabs-com-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kossinlabs-com/openapi/kossinlabs-com-prices-api-openapi.yml
- filename: kossinlabs-com-reports-api-openapi.yml
  format: yaml
  label: Kossin Labs Reports API
  slug: kossinlabs-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kossinlabs-com/openapi/kossinlabs-com-reports-api-openapi.yml
- filename: kossinlabs-com-sample-api-openapi.yml
  format: yaml
  label: Kossin Labs Sample API
  slug: kossinlabs-com-sample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kossinlabs-com/openapi/kossinlabs-com-sample-api-openapi.yml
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
  domain: kossinlabs.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 24 19:47:38 2027 GMT
  host: kossinlabs.com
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
- cert_expires: Feb  2 22:34:10 2027 GMT
  host: api.kossinlabs.com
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
name: Kossin Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kossin Labs, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Kossin Labs
provider_slug: kossinlabs-com
slug: kossinlabs-com-domain-security
source_filename: kossinlabs-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kossinlabs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 19:47:38 2027 GMT\n  hsts: false\n- host: api.kossinlabs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 22:34:10 2027 GMT\n  hsts: null\ndomains:\n- domain: kossinlabs.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kossinlabs-com/security/kossinlabs-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Cattle
- Livestock
- Agriculture
- USDA
- auction prices
---
