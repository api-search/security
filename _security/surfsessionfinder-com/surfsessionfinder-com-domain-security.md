---
api_specs:
- filename: surfsessionfinder-com-admin-api-openapi.yml
  format: yaml
  label: Surf Session Finder Admin API
  slug: surfsessionfinder-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surfsessionfinder-com/openapi/surfsessionfinder-com-admin-api-openapi.yml
- filename: surfsessionfinder-com-cron-api-openapi.yml
  format: yaml
  label: Surf Session Finder Cron API
  slug: surfsessionfinder-com-cron-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surfsessionfinder-com/openapi/surfsessionfinder-com-cron-api-openapi.yml
- filename: surfsessionfinder-com-health-api-openapi.yml
  format: yaml
  label: Surf Session Finder Health API
  slug: surfsessionfinder-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surfsessionfinder-com/openapi/surfsessionfinder-com-health-api-openapi.yml
- filename: surfsessionfinder-com-srf-session-finder-api-api-openapi.yml
  format: yaml
  label: Surf Session Finder SRF Session Finder API
  slug: surfsessionfinder-com-srf-session-finder-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surfsessionfinder-com/openapi/surfsessionfinder-com-srf-session-finder-api-api-openapi.yml
- filename: surfsessionfinder-com-user-api-openapi.yml
  format: yaml
  label: Surf Session Finder User API
  slug: surfsessionfinder-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surfsessionfinder-com/openapi/surfsessionfinder-com-user-api-openapi.yml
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
  domain: surfsessionfinder.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 19:07:00 2027 GMT
  host: surfsessionfinder.com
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
- cert_expires: Feb 14 15:48:57 2027 GMT
  host: ssf-api-au.surfsessionfinder.com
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
name: Surf Session Finder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Surf Session Finder, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Surf Session Finder
provider_slug: surfsessionfinder-com
slug: surfsessionfinder-com-domain-security
source_filename: surfsessionfinder-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: surfsessionfinder.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 19:07:00 2027 GMT\n  hsts: false\n- host: ssf-api-au.surfsessionfinder.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 15:48:57 2027 GMT\n  hsts: null\ndomains:\n- domain: surfsessionfinder.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/surfsessionfinder-com/security/surfsessionfinder-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Surf Parks
- Session Alerts
- Wave Pools
---
