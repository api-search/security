---
api_specs:
- filename: veli-orders-api-openapi.yml
  format: yaml
  label: Veli Orders API
  slug: veli-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veli/openapi/veli-orders-api-openapi.yml
- filename: veli-performance-api-openapi.yml
  format: yaml
  label: Veli Performance API
  slug: veli-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veli/openapi/veli-performance-api-openapi.yml
- filename: veli-portfolios-api-openapi.yml
  format: yaml
  label: Veli Portfolios API
  slug: veli-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veli/openapi/veli-portfolios-api-openapi.yml
- filename: veli-positions-api-openapi.yml
  format: yaml
  label: Veli Positions API
  slug: veli-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veli/openapi/veli-positions-api-openapi.yml
- filename: veli-strategies-api-openapi.yml
  format: yaml
  label: Veli Strategies API
  slug: veli-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veli/openapi/veli-strategies-api-openapi.yml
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
  domain: veli.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 16 23:59:59 2027 GMT
  host: veli.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: api.veli.io
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Veli Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Veli, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Veli
provider_slug: veli
slug: veli-domain-security
source_filename: veli-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: veli.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 16 23:59:59 2027 GMT\n  hsts: false\n- host: api.veli.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: veli.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/veli/security/veli-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Cryptocurrency
- DeFi
- Finance
- Investment
- Portfolio Management
---
