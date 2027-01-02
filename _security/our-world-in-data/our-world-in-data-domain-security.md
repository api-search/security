---
api_specs:
- filename: our-world-in-data-charts-api-openapi.yml
  format: yaml
  label: Our World in Data Charts API
  slug: our-world-in-data-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/our-world-in-data/openapi/our-world-in-data-charts-api-openapi.yml
- filename: our-world-in-data-data-api-openapi.yml
  format: yaml
  label: Our World in Data Data API
  slug: our-world-in-data-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/our-world-in-data/openapi/our-world-in-data-data-api-openapi.yml
- filename: our-world-in-data-health-api-openapi.yml
  format: yaml
  label: Our World in Data Health API
  slug: our-world-in-data-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/our-world-in-data/openapi/our-world-in-data-health-api-openapi.yml
- filename: our-world-in-data-images-api-openapi.yml
  format: yaml
  label: Our World in Data Images API
  slug: our-world-in-data-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/our-world-in-data/openapi/our-world-in-data-images-api-openapi.yml
- filename: our-world-in-data-indicators-api-openapi.yml
  format: yaml
  label: Our World in Data Indicators API
  slug: our-world-in-data-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/our-world-in-data/openapi/our-world-in-data-indicators-api-openapi.yml
- filename: our-world-in-data-metadata-api-openapi.yml
  format: yaml
  label: Our World in Data Metadata API
  slug: our-world-in-data-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/our-world-in-data/openapi/our-world-in-data-metadata-api-openapi.yml
- filename: our-world-in-data-search-api-openapi.yml
  format: yaml
  label: Our World in Data Search API
  slug: our-world-in-data-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/our-world-in-data/openapi/our-world-in-data-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ourworldindata.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
hosts:
- cert_expires: Feb  2 21:16:07 2027 GMT
  host: ourworldindata.org
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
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
name: Our World in Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Our World in Data, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Our World in Data
provider_slug: our-world-in-data
slug: our-world-in-data-domain-security
source_filename: our-world-in-data-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ourworldindata.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 21:16:07 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: ourworldindata.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/our-world-in-data/security/our-world-in-data-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Open Data
- Research
- Statistics
- Data Visualization
- Global Development
- Public Health
- Climate
- Non-Profit
---
