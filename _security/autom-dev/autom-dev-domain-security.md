---
api_specs:
- filename: autom-dev-bing-api-openapi.yml
  format: yaml
  label: Autom Bing API
  slug: autom-dev-bing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autom-dev/openapi/autom-dev-bing-api-openapi.yml
- filename: autom-dev-brave-api-openapi.yml
  format: yaml
  label: Autom Brave API
  slug: autom-dev-brave-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autom-dev/openapi/autom-dev-brave-api-openapi.yml
- filename: autom-dev-duckduckgo-api-openapi.yml
  format: yaml
  label: Autom Duckduckgo API
  slug: autom-dev-duckduckgo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autom-dev/openapi/autom-dev-duckduckgo-api-openapi.yml
- filename: autom-dev-finder-api-openapi.yml
  format: yaml
  label: Autom Finder API
  slug: autom-dev-finder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autom-dev/openapi/autom-dev-finder-api-openapi.yml
- filename: autom-dev-google-api-openapi.yml
  format: yaml
  label: Autom Google API
  slug: autom-dev-google-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autom-dev/openapi/autom-dev-google-api-openapi.yml
- filename: autom-dev-jobs-api-openapi.yml
  format: yaml
  label: Autom Jobs API
  slug: autom-dev-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autom-dev/openapi/autom-dev-jobs-api-openapi.yml
- filename: autom-dev-search-api-openapi.yml
  format: yaml
  label: Autom Search API
  slug: autom-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autom-dev/openapi/autom-dev-search-api-openapi.yml
- filename: autom-dev-stats-api-openapi.yml
  format: yaml
  label: Autom Stats API
  slug: autom-dev-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autom-dev/openapi/autom-dev-stats-api-openapi.yml
- filename: autom-dev-usage-api-openapi.yml
  format: yaml
  label: Autom Usage API
  slug: autom-dev-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autom-dev/openapi/autom-dev-usage-api-openapi.yml
- filename: autom-dev-yahoo-api-openapi.yml
  format: yaml
  label: Autom Yahoo API
  slug: autom-dev-yahoo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autom-dev/openapi/autom-dev-yahoo-api-openapi.yml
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
  domain: autom.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 17:54:55 2027 GMT
  host: www.autom.dev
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
- cert_expires: Feb 23 17:54:55 2027 GMT
  host: docs.autom.dev
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 23 17:54:55 2027 GMT
  host: api.autom.dev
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Autom Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Autom, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Autom
provider_slug: autom-dev
slug: autom-dev-domain-security
source_filename: autom-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.autom.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 17:54:55 2027 GMT\n  hsts: false\n- host: docs.autom.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 17:54:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.autom.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 17:54:55 2027 GMT\n  hsts: false\ndomains:\n- domain: autom.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n \
  \ mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/autom-dev/security/autom-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- SERP
- Search
- Data
- Automation
---
