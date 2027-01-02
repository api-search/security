---
api_specs:
- filename: hotelumo-com-availability-api-openapi.yml
  format: yaml
  label: Hotelumo Availability API
  slug: hotelumo-com-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelumo-com/openapi/hotelumo-com-availability-api-openapi.yml
- filename: hotelumo-com-daily-rates-api-openapi.yml
  format: yaml
  label: Hotelumo Daily rates API
  slug: hotelumo-com-daily-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelumo-com/openapi/hotelumo-com-daily-rates-api-openapi.yml
- filename: hotelumo-com-guests-api-openapi.yml
  format: yaml
  label: Hotelumo Guests API
  slug: hotelumo-com-guests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelumo-com/openapi/hotelumo-com-guests-api-openapi.yml
- filename: hotelumo-com-rate-plans-api-openapi.yml
  format: yaml
  label: Hotelumo Rate plans API
  slug: hotelumo-com-rate-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelumo-com/openapi/hotelumo-com-rate-plans-api-openapi.yml
- filename: hotelumo-com-reservations-api-openapi.yml
  format: yaml
  label: Hotelumo Reservations API
  slug: hotelumo-com-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelumo-com/openapi/hotelumo-com-reservations-api-openapi.yml
- filename: hotelumo-com-room-types-api-openapi.yml
  format: yaml
  label: Hotelumo Room types API
  slug: hotelumo-com-room-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelumo-com/openapi/hotelumo-com-room-types-api-openapi.yml
- filename: hotelumo-com-rooms-api-openapi.yml
  format: yaml
  label: Hotelumo Rooms API
  slug: hotelumo-com-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelumo-com/openapi/hotelumo-com-rooms-api-openapi.yml
- filename: hotelumo-com-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: Hotelumo Webhook subscriptions API
  slug: hotelumo-com-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelumo-com/openapi/hotelumo-com-webhook-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hotelumo.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 23:59:59 2027 GMT
  host: hotelumo.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 23:59:59 2027 GMT
  host: www.hotelumo.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 23:59:59 2027 GMT
  host: api.hotelumo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hotelumo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hotelumo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Hotelumo
provider_slug: hotelumo-com
slug: hotelumo-com-domain-security
source_filename: hotelumo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hotelumo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 23:59:59 2027 GMT\n  hsts: false\n- host: www.hotelumo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 23:59:59 2027 GMT\n  hsts: false\n- host: api.hotelumo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hotelumo.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hotelumo-com/security/hotelumo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Hotel Management
- Hospitality
- Software-as-a-Service
- Reservations
- Guest Services
- Company
---
