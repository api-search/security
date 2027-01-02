---
api_specs:
- filename: brandtrack-accounts-api-openapi.yml
  format: yaml
  label: Brandtrack Accounts API
  slug: brandtrack-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandtrack/openapi/brandtrack-accounts-api-openapi.yml
- filename: brandtrack-groups-api-openapi.yml
  format: yaml
  label: Brandtrack Groups API
  slug: brandtrack-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandtrack/openapi/brandtrack-groups-api-openapi.yml
- filename: brandtrack-locations-api-openapi.yml
  format: yaml
  label: Brandtrack Locations API
  slug: brandtrack-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandtrack/openapi/brandtrack-locations-api-openapi.yml
- filename: brandtrack-other-api-openapi.yml
  format: yaml
  label: Brandtrack Other API
  slug: brandtrack-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandtrack/openapi/brandtrack-other-api-openapi.yml
- filename: brandtrack-partner-api-openapi.yml
  format: yaml
  label: Brandtrack Partner API
  slug: brandtrack-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandtrack/openapi/brandtrack-partner-api-openapi.yml
- filename: brandtrack-roles-api-openapi.yml
  format: yaml
  label: Brandtrack Roles API
  slug: brandtrack-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandtrack/openapi/brandtrack-roles-api-openapi.yml
- filename: brandtrack-subscriptions-api-openapi.yml
  format: yaml
  label: Brandtrack Subscriptions API
  slug: brandtrack-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandtrack/openapi/brandtrack-subscriptions-api-openapi.yml
- filename: brandtrack-users-api-openapi.yml
  format: yaml
  label: Brandtrack Users API
  slug: brandtrack-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandtrack/openapi/brandtrack-users-api-openapi.yml
- filename: brandtrack-zones-api-openapi.yml
  format: yaml
  label: Brandtrack Zones API
  slug: brandtrack-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandtrack/openapi/brandtrack-zones-api-openapi.yml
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
  domain: brandtrack.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: brandtrack.fm
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 18:15:58 2027 GMT
  host: www.brandtrack.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 24 04:09:16 2027 GMT
  host: developers.brandtrack.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 23 23:59:59 2027 GMT
  host: api.brandtrack.fm
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Brandtrack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Brandtrack, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Brandtrack
provider_slug: brandtrack
slug: brandtrack-domain-security
source_filename: brandtrack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.brandtrack.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 18:15:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.brandtrack.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 24 04:09:16 2027 GMT\n  hsts: false\n- host: api.brandtrack.fm\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 23 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: brandtrack.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain:\
  \ brandtrack.fm\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brandtrack/security/brandtrack-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Music
- Background Music
- Audio
- Streaming
- Retail
- Hospitality
- In-Store Experience
- Media
- Sound
---
