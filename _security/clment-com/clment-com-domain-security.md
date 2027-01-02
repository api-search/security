---
api_specs:
- filename: clment-com-collaborators-api-openapi.yml
  format: yaml
  label: Clment Collaborators API
  slug: clment-com-collaborators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clment-com/openapi/clment-com-collaborators-api-openapi.yml
- filename: clment-com-contracts-api-openapi.yml
  format: yaml
  label: Clment Contracts API
  slug: clment-com-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clment-com/openapi/clment-com-contracts-api-openapi.yml
- filename: clment-com-conversion-api-openapi.yml
  format: yaml
  label: Clment Conversion API
  slug: clment-com-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clment-com/openapi/clment-com-conversion-api-openapi.yml
- filename: clment-com-insights-api-openapi.yml
  format: yaml
  label: Clment Insights API
  slug: clment-com-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clment-com/openapi/clment-com-insights-api-openapi.yml
- filename: clment-com-jobs-api-openapi.yml
  format: yaml
  label: Clment Jobs API
  slug: clment-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clment-com/openapi/clment-com-jobs-api-openapi.yml
- filename: clment-com-key-dates-api-openapi.yml
  format: yaml
  label: Clment Key dates API
  slug: clment-com-key-dates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clment-com/openapi/clment-com-key-dates-api-openapi.yml
- filename: clment-com-reviews-api-openapi.yml
  format: yaml
  label: Clment Reviews API
  slug: clment-com-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clment-com/openapi/clment-com-reviews-api-openapi.yml
- filename: clment-com-rulebooks-api-openapi.yml
  format: yaml
  label: Clment Rulebooks API
  slug: clment-com-rulebooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clment-com/openapi/clment-com-rulebooks-api-openapi.yml
- filename: clment-com-search-api-openapi.yml
  format: yaml
  label: Clment Search API
  slug: clment-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clment-com/openapi/clment-com-search-api-openapi.yml
- filename: clment-com-taxonomy-api-openapi.yml
  format: yaml
  label: Clment Taxonomy API
  slug: clment-com-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clment-com/openapi/clment-com-taxonomy-api-openapi.yml
- filename: clment-com-usage-api-openapi.yml
  format: yaml
  label: Clment Usage API
  slug: clment-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clment-com/openapi/clment-com-usage-api-openapi.yml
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
  domain: clment.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  2 12:43:00 2027 GMT
  host: clment.com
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
- cert_expires: Feb 14 12:01:32 2027 GMT
  host: api-us.clment.com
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
- cert_expires: Feb 14 12:01:32 2027 GMT
  host: api-eu.clment.com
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
name: Clment Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clment, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Clment
provider_slug: clment-com
slug: clment-com-domain-security
source_filename: clment-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: clment.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 12:43:00 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api-us.clment.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 12:01:32 2027 GMT\n  hsts: null\n- host: api-eu.clment.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 12:01:32 2027 GMT\n  hsts: null\ndomains:\n- domain: clment.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n\
  \  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clment-com/security/clment-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Contract Review
- Legal Tech
- Artificial Intelligence
- Contract Management
- Redlining
- MCP
- REST API
---
