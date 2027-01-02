---
api_specs:
- filename: awardtravelfinder-com-agent-api-openapi.yml
  format: yaml
  label: Award Travel Finder Agent API
  slug: awardtravelfinder-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awardtravelfinder-com/openapi/awardtravelfinder-com-agent-api-openapi.yml
- filename: awardtravelfinder-com-airlines-api-openapi.yml
  format: yaml
  label: Award Travel Finder Airlines API
  slug: awardtravelfinder-com-airlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awardtravelfinder-com/openapi/awardtravelfinder-com-airlines-api-openapi.yml
- filename: awardtravelfinder-com-british-airways-admin-only-api-openapi.yml
  format: yaml
  label: Award Travel Finder British Airways (Admin Only) API
  slug: awardtravelfinder-com-british-airways-admin-only-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awardtravelfinder-com/openapi/awardtravelfinder-com-british-airways-admin-only-api-openapi.yml
- filename: awardtravelfinder-com-cathay-pacific-api-openapi.yml
  format: yaml
  label: Award Travel Finder Cathay Pacific API
  slug: awardtravelfinder-com-cathay-pacific-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awardtravelfinder-com/openapi/awardtravelfinder-com-cathay-pacific-api-openapi.yml
- filename: awardtravelfinder-com-hotels-api-openapi.yml
  format: yaml
  label: Award Travel Finder Hotels API
  slug: awardtravelfinder-com-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awardtravelfinder-com/openapi/awardtravelfinder-com-hotels-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: awardtravelfinder.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 23:46:27 2027 GMT
  host: awardtravelfinder.com
  hsts: true
  hsts_max_age: 63072000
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
name: Award Travel Finder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Award Travel Finder, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Award Travel Finder
provider_slug: awardtravelfinder-com
slug: awardtravelfinder-com-domain-security
source_filename: awardtravelfinder-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: awardtravelfinder.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:46:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: awardtravelfinder.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/awardtravelfinder-com/security/awardtravelfinder-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Travel
- Awards
- Artificial Intelligence
- Flights
- Loyalty
---
