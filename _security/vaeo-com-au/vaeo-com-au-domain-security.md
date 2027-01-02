---
api_specs:
- filename: vaeo-com-au-admin-api-openapi.yml
  format: yaml
  label: Vaeo Admin API
  slug: vaeo-com-au-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaeo-com-au/openapi/vaeo-com-au-admin-api-openapi.yml
- filename: vaeo-com-au-export-csv-api-openapi.yml
  format: yaml
  label: Vaeo Export.csv API
  slug: vaeo-com-au-export-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaeo-com-au/openapi/vaeo-com-au-export-csv-api-openapi.yml
- filename: vaeo-com-au-login-api-openapi.yml
  format: yaml
  label: Vaeo Login API
  slug: vaeo-com-au-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaeo-com-au/openapi/vaeo-com-au-login-api-openapi.yml
- filename: vaeo-com-au-logout-api-openapi.yml
  format: yaml
  label: Vaeo Logout API
  slug: vaeo-com-au-logout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaeo-com-au/openapi/vaeo-com-au-logout-api-openapi.yml
- filename: vaeo-com-au-me-api-openapi.yml
  format: yaml
  label: Vaeo Me API
  slug: vaeo-com-au-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaeo-com-au/openapi/vaeo-com-au-me-api-openapi.yml
- filename: vaeo-com-au-region-api-openapi.yml
  format: yaml
  label: Vaeo Region API
  slug: vaeo-com-au-region-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaeo-com-au/openapi/vaeo-com-au-region-api-openapi.yml
- filename: vaeo-com-au-regions-api-openapi.yml
  format: yaml
  label: Vaeo Regions API
  slug: vaeo-com-au-regions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaeo-com-au/openapi/vaeo-com-au-regions-api-openapi.yml
- filename: vaeo-com-au-roaster-api-openapi.yml
  format: yaml
  label: Vaeo Roaster API
  slug: vaeo-com-au-roaster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaeo-com-au/openapi/vaeo-com-au-roaster-api-openapi.yml
- filename: vaeo-com-au-suburb-api-openapi.yml
  format: yaml
  label: Vaeo Suburb API
  slug: vaeo-com-au-suburb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaeo-com-au/openapi/vaeo-com-au-suburb-api-openapi.yml
- filename: vaeo-com-au-venue-api-openapi.yml
  format: yaml
  label: Vaeo Venue API
  slug: vaeo-com-au-venue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaeo-com-au/openapi/vaeo-com-au-venue-api-openapi.yml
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
  domain: vaeo.com.au
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 21 04:35:36 2027 GMT
  host: vaeo.com.au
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
- cert_expires: Feb 24 04:48:45 2027 GMT
  host: app.vaeo.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Vaeo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vaeo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Vaeo
provider_slug: vaeo-com-au
slug: vaeo-com-au-domain-security
source_filename: vaeo-com-au-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vaeo.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 04:35:36 2027 GMT\n  hsts: false\n- host: app.vaeo.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 04:48:45 2027 GMT\n  hsts: null\ndomains:\n- domain: vaeo.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vaeo-com-au/security/vaeo-com-au-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Business Intelligence
- Marketing
- Australia
- Analytics
---
