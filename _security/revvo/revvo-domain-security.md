---
api_specs:
- filename: revvo-api-keys-api-openapi.yml
  format: yaml
  label: Revvo Api-keys API
  slug: revvo-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revvo/openapi/revvo-api-keys-api-openapi.yml
- filename: revvo-auth-api-openapi.yml
  format: yaml
  label: Revvo Auth API
  slug: revvo-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revvo/openapi/revvo-auth-api-openapi.yml
- filename: revvo-device-api-openapi.yml
  format: yaml
  label: Revvo Device API
  slug: revvo-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revvo/openapi/revvo-device-api-openapi.yml
- filename: revvo-event-api-openapi.yml
  format: yaml
  label: Revvo Event API
  slug: revvo-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revvo/openapi/revvo-event-api-openapi.yml
- filename: revvo-fleet-api-openapi.yml
  format: yaml
  label: Revvo Fleet API
  slug: revvo-fleet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revvo/openapi/revvo-fleet-api-openapi.yml
- filename: revvo-tire-operation-api-openapi.yml
  format: yaml
  label: Revvo Tire Operation API
  slug: revvo-tire-operation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revvo/openapi/revvo-tire-operation-api-openapi.yml
- filename: revvo-vehicle-api-openapi.yml
  format: yaml
  label: Revvo Vehicle API
  slug: revvo-vehicle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revvo/openapi/revvo-vehicle-api-openapi.yml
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
  domain: revvo.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 03:07:03 2027 GMT
  host: www.revvo.ai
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
- cert_expires: Feb  5 20:33:44 2027 GMT
  host: api.revvo.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Revvo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Revvo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Revvo
provider_slug: revvo
slug: revvo-domain-security
source_filename: revvo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.revvo.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 03:07:03 2027 GMT\n  hsts: false\n- host: api.revvo.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 20:33:44 2027 GMT\n  hsts: null\ndomains:\n- domain: revvo.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/revvo/security/revvo-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Fleet Management
- Transportation
- Tire Management
- TPMS
- Telematics
- IoT
- Logistics
---
