---
api_specs:
- filename: flipturn-access-ids-api-openapi.yml
  format: yaml
  label: Flipturn Access IDs API
  slug: flipturn-access-ids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipturn/openapi/flipturn-access-ids-api-openapi.yml
- filename: flipturn-alerts-api-openapi.yml
  format: yaml
  label: Flipturn Alerts API
  slug: flipturn-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipturn/openapi/flipturn-alerts-api-openapi.yml
- filename: flipturn-charger-health-api-openapi.yml
  format: yaml
  label: Flipturn Charger Health API
  slug: flipturn-charger-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipturn/openapi/flipturn-charger-health-api-openapi.yml
- filename: flipturn-chargers-api-openapi.yml
  format: yaml
  label: Flipturn Chargers API
  slug: flipturn-chargers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipturn/openapi/flipturn-chargers-api-openapi.yml
- filename: flipturn-charging-sessions-api-openapi.yml
  format: yaml
  label: Flipturn Charging Sessions API
  slug: flipturn-charging-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipturn/openapi/flipturn-charging-sessions-api-openapi.yml
- filename: flipturn-departure-times-api-openapi.yml
  format: yaml
  label: Flipturn Departure Times API
  slug: flipturn-departure-times-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipturn/openapi/flipturn-departure-times-api-openapi.yml
- filename: flipturn-errors-api-openapi.yml
  format: yaml
  label: Flipturn Errors API
  slug: flipturn-errors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipturn/openapi/flipturn-errors-api-openapi.yml
- filename: flipturn-maintenance-windows-api-openapi.yml
  format: yaml
  label: Flipturn Maintenance Windows API
  slug: flipturn-maintenance-windows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipturn/openapi/flipturn-maintenance-windows-api-openapi.yml
- filename: flipturn-ocpp-messages-api-openapi.yml
  format: yaml
  label: Flipturn OCPP Messages API
  slug: flipturn-ocpp-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipturn/openapi/flipturn-ocpp-messages-api-openapi.yml
- filename: flipturn-reservations-api-openapi.yml
  format: yaml
  label: Flipturn Reservations API
  slug: flipturn-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipturn/openapi/flipturn-reservations-api-openapi.yml
- filename: flipturn-site-power-limits-api-openapi.yml
  format: yaml
  label: Flipturn Site Power Limits API
  slug: flipturn-site-power-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipturn/openapi/flipturn-site-power-limits-api-openapi.yml
- filename: flipturn-sites-api-openapi.yml
  format: yaml
  label: Flipturn Sites API
  slug: flipturn-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipturn/openapi/flipturn-sites-api-openapi.yml
- filename: flipturn-vehicles-api-openapi.yml
  format: yaml
  label: Flipturn Vehicles API
  slug: flipturn-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipturn/openapi/flipturn-vehicles-api-openapi.yml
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
  domain: getflipturn.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  8 22:06:17 2027 GMT
  host: www.getflipturn.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 14 01:37:35 2027 GMT
  host: api-docs.getflipturn.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 29 22:53:34 2027 GMT
  host: api.getflipturn.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Flipturn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flipturn, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Flipturn
provider_slug: flipturn
slug: flipturn-domain-security
source_filename: flipturn-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getflipturn.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 22:06:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-docs.getflipturn.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 01:37:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.getflipturn.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 22:53:34 2027 GMT\n  hsts: null\ndomains:\n- domain: getflipturn.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flipturn/security/flipturn-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- EV Charging
- Electric Vehicles
- Fleet Management
- Energy
- Charging Infrastructure
- OCPP
- OCPI
- Mobility
- REST API
---
