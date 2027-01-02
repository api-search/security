---
api_specs:
- filename: fleetsu-accounts-api-openapi.yml
  format: yaml
  label: Fleetsu Accounts API
  slug: fleetsu-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetsu/openapi/fleetsu-accounts-api-openapi.yml
- filename: fleetsu-assets-api-openapi.yml
  format: yaml
  label: Fleetsu Assets API
  slug: fleetsu-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetsu/openapi/fleetsu-assets-api-openapi.yml
- filename: fleetsu-devices-api-openapi.yml
  format: yaml
  label: Fleetsu Devices API
  slug: fleetsu-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetsu/openapi/fleetsu-devices-api-openapi.yml
- filename: fleetsu-driver-api-openapi.yml
  format: yaml
  label: Fleetsu Driver API
  slug: fleetsu-driver-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetsu/openapi/fleetsu-driver-api-openapi.yml
- filename: fleetsu-events-api-openapi.yml
  format: yaml
  label: Fleetsu Events API
  slug: fleetsu-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetsu/openapi/fleetsu-events-api-openapi.yml
- filename: fleetsu-faults-api-openapi.yml
  format: yaml
  label: Fleetsu Faults API
  slug: fleetsu-faults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetsu/openapi/fleetsu-faults-api-openapi.yml
- filename: fleetsu-fences-api-openapi.yml
  format: yaml
  label: Fleetsu Fences API
  slug: fleetsu-fences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetsu/openapi/fleetsu-fences-api-openapi.yml
- filename: fleetsu-general-api-openapi.yml
  format: yaml
  label: Fleetsu General API
  slug: fleetsu-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetsu/openapi/fleetsu-general-api-openapi.yml
- filename: fleetsu-groups-api-openapi.yml
  format: yaml
  label: Fleetsu Groups API
  slug: fleetsu-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetsu/openapi/fleetsu-groups-api-openapi.yml
- filename: fleetsu-installs-api-openapi.yml
  format: yaml
  label: Fleetsu Installs API
  slug: fleetsu-installs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetsu/openapi/fleetsu-installs-api-openapi.yml
- filename: fleetsu-kpi-api-openapi.yml
  format: yaml
  label: Fleetsu KPI API
  slug: fleetsu-kpi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetsu/openapi/fleetsu-kpi-api-openapi.yml
- filename: fleetsu-logbooks-api-openapi.yml
  format: yaml
  label: Fleetsu Logbooks API
  slug: fleetsu-logbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetsu/openapi/fleetsu-logbooks-api-openapi.yml
- filename: fleetsu-maps-api-openapi.yml
  format: yaml
  label: Fleetsu Maps API
  slug: fleetsu-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetsu/openapi/fleetsu-maps-api-openapi.yml
- filename: fleetsu-reports-api-openapi.yml
  format: yaml
  label: Fleetsu Reports API
  slug: fleetsu-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetsu/openapi/fleetsu-reports-api-openapi.yml
- filename: fleetsu-subscriptions-api-openapi.yml
  format: yaml
  label: Fleetsu Subscriptions API
  slug: fleetsu-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetsu/openapi/fleetsu-subscriptions-api-openapi.yml
- filename: fleetsu-tags-api-openapi.yml
  format: yaml
  label: Fleetsu Tags API
  slug: fleetsu-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetsu/openapi/fleetsu-tags-api-openapi.yml
- filename: fleetsu-trips-api-openapi.yml
  format: yaml
  label: Fleetsu Trips API
  slug: fleetsu-trips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetsu/openapi/fleetsu-trips-api-openapi.yml
- filename: fleetsu-user-api-openapi.yml
  format: yaml
  label: Fleetsu User API
  slug: fleetsu-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetsu/openapi/fleetsu-user-api-openapi.yml
- filename: fleetsu-users-api-openapi.yml
  format: yaml
  label: Fleetsu Users API
  slug: fleetsu-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetsu/openapi/fleetsu-users-api-openapi.yml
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
  domain: fleetsu.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Feb  8 19:15:06 2027 GMT
  host: fleetsu.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  8 19:15:06 2027 GMT
  host: api-docs.fleetsu.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  8 19:15:06 2027 GMT
  host: api.fleetsu.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fleetsu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fleetsu, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fleetsu
provider_slug: fleetsu
slug: fleetsu-domain-security
source_filename: fleetsu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fleetsu.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 19:15:06 2027 GMT\n  hsts: null\n- host: api-docs.fleetsu.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 19:15:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.fleetsu.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 19:15:06 2027 GMT\n  hsts: null\ndomains:\n- domain: fleetsu.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - postman\n\
  \  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fleetsu/security/fleetsu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fleet Management
- Telematics
- GPS Tracking
- Connected Vehicles
- Logistics
- Driver Safety
- Australia
---
