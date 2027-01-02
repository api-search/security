---
api_specs:
- filename: kicksma-sh-clubs-api-openapi.yml
  format: yaml
  label: Kicksmash Clubs API
  slug: kicksma-sh-clubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kicksma-sh/openapi/kicksma-sh-clubs-api-openapi.yml
- filename: kicksma-sh-coaches-api-openapi.yml
  format: yaml
  label: Kicksmash Coaches API
  slug: kicksma-sh-coaches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kicksma-sh/openapi/kicksma-sh-coaches-api-openapi.yml
- filename: kicksma-sh-groups-api-openapi.yml
  format: yaml
  label: Kicksmash Groups API
  slug: kicksma-sh-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kicksma-sh/openapi/kicksma-sh-groups-api-openapi.yml
- filename: kicksma-sh-keys-api-openapi.yml
  format: yaml
  label: Kicksmash Keys API
  slug: kicksma-sh-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kicksma-sh/openapi/kicksma-sh-keys-api-openapi.yml
- filename: kicksma-sh-matches-api-openapi.yml
  format: yaml
  label: Kicksmash Matches API
  slug: kicksma-sh-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kicksma-sh/openapi/kicksma-sh-matches-api-openapi.yml
- filename: kicksma-sh-schedules-api-openapi.yml
  format: yaml
  label: Kicksmash Schedules API
  slug: kicksma-sh-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kicksma-sh/openapi/kicksma-sh-schedules-api-openapi.yml
- filename: kicksma-sh-series-api-openapi.yml
  format: yaml
  label: Kicksmash Series API
  slug: kicksma-sh-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kicksma-sh/openapi/kicksma-sh-series-api-openapi.yml
- filename: kicksma-sh-venues-api-openapi.yml
  format: yaml
  label: Kicksmash Venues API
  slug: kicksma-sh-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kicksma-sh/openapi/kicksma-sh-venues-api-openapi.yml
- filename: kicksma-sh-webhooks-api-openapi.yml
  format: yaml
  label: Kicksmash Webhooks API
  slug: kicksma-sh-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kicksma-sh/openapi/kicksma-sh-webhooks-api-openapi.yml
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
  domain: kicksma.sh
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 01:56:26 2027 GMT
  host: kicksma.sh
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kicksmash Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kicksmash, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Kicksmash
provider_slug: kicksma-sh
slug: kicksma-sh-domain-security
source_filename: kicksma-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kicksma.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 01:56:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: kicksma.sh\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kicksma-sh/security/kicksma-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Padel
- Sports
- Matchmaking
- Mobile App
- Social
---
