---
api_specs:
- filename: predixsport-com-calibration-api-openapi.yml
  format: yaml
  label: Predixsport Calibration API
  slug: predixsport-com-calibration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predixsport-com/openapi/predixsport-com-calibration-api-openapi.yml
- filename: predixsport-com-catalog-api-openapi.yml
  format: yaml
  label: Predixsport Catalog API
  slug: predixsport-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predixsport-com/openapi/predixsport-com-catalog-api-openapi.yml
- filename: predixsport-com-clubs-api-openapi.yml
  format: yaml
  label: Predixsport Clubs API
  slug: predixsport-com-clubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predixsport-com/openapi/predixsport-com-clubs-api-openapi.yml
- filename: predixsport-com-fantasy-api-openapi.yml
  format: yaml
  label: Predixsport Fantasy API
  slug: predixsport-com-fantasy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predixsport-com/openapi/predixsport-com-fantasy-api-openapi.yml
- filename: predixsport-com-meta-api-openapi.yml
  format: yaml
  label: Predixsport Meta API
  slug: predixsport-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predixsport-com/openapi/predixsport-com-meta-api-openapi.yml
- filename: predixsport-com-performance-api-openapi.yml
  format: yaml
  label: Predixsport Performance API
  slug: predixsport-com-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predixsport-com/openapi/predixsport-com-performance-api-openapi.yml
- filename: predixsport-com-players-api-openapi.yml
  format: yaml
  label: Predixsport Players API
  slug: predixsport-com-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predixsport-com/openapi/predixsport-com-players-api-openapi.yml
- filename: predixsport-com-predictions-api-openapi.yml
  format: yaml
  label: Predixsport Predictions API
  slug: predixsport-com-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predixsport-com/openapi/predixsport-com-predictions-api-openapi.yml
- filename: predixsport-com-ratings-api-openapi.yml
  format: yaml
  label: Predixsport Ratings API
  slug: predixsport-com-ratings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predixsport-com/openapi/predixsport-com-ratings-api-openapi.yml
- filename: predixsport-com-simulations-api-openapi.yml
  format: yaml
  label: Predixsport Simulations API
  slug: predixsport-com-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predixsport-com/openapi/predixsport-com-simulations-api-openapi.yml
- filename: predixsport-com-teams-api-openapi.yml
  format: yaml
  label: Predixsport Teams API
  slug: predixsport-com-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predixsport-com/openapi/predixsport-com-teams-api-openapi.yml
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
  domain: predixsport.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 12:00:34 2027 GMT
  host: predixsport.com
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
- cert_expires: Jan 24 12:00:34 2027 GMT
  host: api.predixsport.com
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
name: Predixsport Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Predixsport, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Predixsport
provider_slug: predixsport-com
slug: predixsport-com-domain-security
source_filename: predixsport-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: predixsport.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 12:00:34 2027 GMT\n  hsts: false\n- host: api.predixsport.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 12:00:34 2027 GMT\n  hsts: null\ndomains:\n- domain: predixsport.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/predixsport-com/security/predixsport-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Sports
- Artificial Intelligence
- Predictions
- Analytics
- Basketball
- Football
- Tennis
---
