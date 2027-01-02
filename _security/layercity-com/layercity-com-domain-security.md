---
api_specs:
- filename: layercity-com-changes-api-openapi.yml
  format: yaml
  label: Layercity Changes API
  slug: layercity-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layercity-com/openapi/layercity-com-changes-api-openapi.yml
- filename: layercity-com-filters-api-openapi.yml
  format: yaml
  label: Layercity Filters API
  slug: layercity-com-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layercity-com/openapi/layercity-com-filters-api-openapi.yml
- filename: layercity-com-history-api-openapi.yml
  format: yaml
  label: Layercity History API
  slug: layercity-com-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layercity-com/openapi/layercity-com-history-api-openapi.yml
- filename: layercity-com-legacy-api-openapi.yml
  format: yaml
  label: Layercity Legacy API
  slug: layercity-com-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layercity-com/openapi/layercity-com-legacy-api-openapi.yml
- filename: layercity-com-listings-api-openapi.yml
  format: yaml
  label: Layercity Listings API
  slug: layercity-com-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layercity-com/openapi/layercity-com-listings-api-openapi.yml
- filename: layercity-com-market-rents-api-openapi.yml
  format: yaml
  label: Layercity Market Rents API
  slug: layercity-com-market-rents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layercity-com/openapi/layercity-com-market-rents-api-openapi.yml
- filename: layercity-com-properties-api-openapi.yml
  format: yaml
  label: Layercity Properties API
  slug: layercity-com-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layercity-com/openapi/layercity-com-properties-api-openapi.yml
- filename: layercity-com-reference-api-openapi.yml
  format: yaml
  label: Layercity Reference API
  slug: layercity-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layercity-com/openapi/layercity-com-reference-api-openapi.yml
- filename: layercity-com-rent-estimates-api-openapi.yml
  format: yaml
  label: Layercity Rent Estimates API
  slug: layercity-com-rent-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/layercity-com/openapi/layercity-com-rent-estimates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: layercity.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 00:55:18 2027 GMT
  host: layercity.com
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Layercity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Layercity, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Layercity
provider_slug: layercity-com
slug: layercity-com-domain-security
source_filename: layercity-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: layercity.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 00:55:18 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: layercity.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/layercity-com/security/layercity-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- Data API
- MCP
- Datasets
- Company
---
