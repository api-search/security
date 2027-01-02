---
api_specs:
- filename: upsellguru-availability-api-openapi.yml
  format: yaml
  label: UpsellGuru Availability API
  slug: upsellguru-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsellguru/openapi/upsellguru-availability-api-openapi.yml
- filename: upsellguru-bookedextras-api-openapi.yml
  format: yaml
  label: UpsellGuru Booked Extras API
  slug: upsellguru-bookedextras-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsellguru/openapi/upsellguru-bookedextras-api-openapi.yml
- filename: upsellguru-extratypes-api-openapi.yml
  format: yaml
  label: UpsellGuru Extra Types API
  slug: upsellguru-extratypes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsellguru/openapi/upsellguru-extratypes-api-openapi.yml
- filename: upsellguru-hotels-api-openapi.yml
  format: yaml
  label: UpsellGuru Hotels API
  slug: upsellguru-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsellguru/openapi/upsellguru-hotels-api-openapi.yml
- filename: upsellguru-reservations-api-openapi.yml
  format: yaml
  label: UpsellGuru Reservations API
  slug: upsellguru-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsellguru/openapi/upsellguru-reservations-api-openapi.yml
- filename: upsellguru-roomtypes-api-openapi.yml
  format: yaml
  label: UpsellGuru Room Types API
  slug: upsellguru-roomtypes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsellguru/openapi/upsellguru-roomtypes-api-openapi.yml
- filename: upsellguru-roomupgrades-api-openapi.yml
  format: yaml
  label: UpsellGuru Room Upgrades API
  slug: upsellguru-roomupgrades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsellguru/openapi/upsellguru-roomupgrades-api-openapi.yml
- filename: upsellguru-upgradebids-api-openapi.yml
  format: yaml
  label: UpsellGuru Upgrade Bids API
  slug: upsellguru-upgradebids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsellguru/openapi/upsellguru-upgradebids-api-openapi.yml
- filename: upsellguru-users-api-openapi.yml
  format: yaml
  label: UpsellGuru Users API
  slug: upsellguru-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upsellguru/openapi/upsellguru-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: upsellguru.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - slack
hosts:
- cert_expires: Feb  3 05:50:09 2027 GMT
  host: upsellguru.com
  hsts: null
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
- cert_expires: Feb  3 05:50:09 2027 GMT
  host: api.upsellguru.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: UpsellGuru Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UpsellGuru, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: UpsellGuru
provider_slug: upsellguru
slug: upsellguru-domain-security
source_filename: upsellguru-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: upsellguru.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 05:50:09 2027 GMT\n  hsts: null\n- host: api.upsellguru.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 05:50:09 2027 GMT\n  hsts: null\ndomains:\n- domain: upsellguru.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - slack\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/upsellguru/security/upsellguru-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Hospitality
- Software-as-a-Service
- Revenue
- Upselling
---
