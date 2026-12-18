---
api_specs:
- filename: heycharge-auth-api-openapi.yml
  format: yaml
  label: HeyCharge Auth API
  slug: heycharge-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heycharge/openapi/heycharge-auth-api-openapi.yml
- filename: heycharge-chargers-api-openapi.yml
  format: yaml
  label: HeyCharge Chargers API
  slug: heycharge-chargers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heycharge/openapi/heycharge-chargers-api-openapi.yml
- filename: heycharge-properties-api-openapi.yml
  format: yaml
  label: HeyCharge Properties API
  slug: heycharge-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heycharge/openapi/heycharge-properties-api-openapi.yml
- filename: heycharge-sessions-api-openapi.yml
  format: yaml
  label: HeyCharge Sessions API
  slug: heycharge-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heycharge/openapi/heycharge-sessions-api-openapi.yml
- filename: heycharge-sites-api-openapi.yml
  format: yaml
  label: HeyCharge Sites API
  slug: heycharge-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heycharge/openapi/heycharge-sites-api-openapi.yml
- filename: heycharge-users-api-openapi.yml
  format: yaml
  label: HeyCharge Users API
  slug: heycharge-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heycharge/openapi/heycharge-users-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: heycharge.com
  spf: true
hosts:
- cert_expires: Mar  8 20:16:02 2027 GMT
  host: heycharge.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: HeyCharge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HeyCharge, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: HeyCharge
provider_slug: heycharge
slug: heycharge-domain-security
source_filename: heycharge-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: heycharge.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 20:16:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: heycharge.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/heycharge/security/heycharge-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- EV Charging
- Electric Vehicles
- Charge Point Management
- Bluetooth
- OCPP
- Energy
- SDK
---
