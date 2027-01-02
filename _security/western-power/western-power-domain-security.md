---
api_specs:
- filename: western-power-content-api-openapi.yml
  format: yaml
  label: Western Power Content API
  slug: western-power-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/western-power/openapi/western-power-content-api-openapi.yml
- filename: western-power-metadata-api-openapi.yml
  format: yaml
  label: Western Power Metadata API
  slug: western-power-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/western-power/openapi/western-power-metadata-api-openapi.yml
- filename: western-power-outages-api-openapi.yml
  format: yaml
  label: Western Power Outages API
  slug: western-power-outages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/western-power/openapi/western-power-outages-api-openapi.yml
- filename: western-power-query-api-openapi.yml
  format: yaml
  label: Western Power Query API
  slug: western-power-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/western-power/openapi/western-power-query-api-openapi.yml
- filename: western-power-search-api-openapi.yml
  format: yaml
  label: Western Power Search API
  slug: western-power-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/western-power/openapi/western-power-search-api-openapi.yml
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
  domain: westernpower.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - facebook
  - google
hosts:
- cert_expires: Feb 10 23:59:59 2027 GMT
  host: www.westernpower.com.au
  hsts: true
  hsts_max_age: 31536000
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
- host: services.westernpower.com.au
  https: false
  https_record:
    present: false
- cert_expires: May 20 23:59:59 2027 GMT
  host: www.mywpprojects.westernpower.com.au
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Western Power Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Western Power, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Western Power
provider_slug: western-power
slug: western-power-domain-security
source_filename: western-power-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.westernpower.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: services.westernpower.com.au\n  https_record:\n    present: false\n  https: false\n- host: www.mywpprojects.westernpower.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: westernpower.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/western-power/security/western-power-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- Australia
- Utilities
- Electricity
- Grid
- Network Distribution
- Smart Metering
- Open Data
- GIS
- Outages
---
