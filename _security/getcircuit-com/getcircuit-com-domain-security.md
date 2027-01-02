---
api_specs:
- filename: getcircuit-com-couriers-api-openapi.yml
  format: yaml
  label: Circuit Couriers API
  slug: getcircuit-com-couriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcircuit-com/openapi/getcircuit-com-couriers-api-openapi.yml
- filename: getcircuit-com-depots-api-openapi.yml
  format: yaml
  label: Circuit Depots API
  slug: getcircuit-com-depots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcircuit-com/openapi/getcircuit-com-depots-api-openapi.yml
- filename: getcircuit-com-drivers-api-openapi.yml
  format: yaml
  label: Circuit Drivers API
  slug: getcircuit-com-drivers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcircuit-com/openapi/getcircuit-com-drivers-api-openapi.yml
- filename: getcircuit-com-live-plans-api-openapi.yml
  format: yaml
  label: Circuit Live Plans API
  slug: getcircuit-com-live-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcircuit-com/openapi/getcircuit-com-live-plans-api-openapi.yml
- filename: getcircuit-com-live-stops-api-openapi.yml
  format: yaml
  label: Circuit Live Stops API
  slug: getcircuit-com-live-stops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcircuit-com/openapi/getcircuit-com-live-stops-api-openapi.yml
- filename: getcircuit-com-members-api-openapi.yml
  format: yaml
  label: Circuit Members API
  slug: getcircuit-com-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcircuit-com/openapi/getcircuit-com-members-api-openapi.yml
- filename: getcircuit-com-operations-api-openapi.yml
  format: yaml
  label: Circuit Operations API
  slug: getcircuit-com-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcircuit-com/openapi/getcircuit-com-operations-api-openapi.yml
- filename: getcircuit-com-orders-api-openapi.yml
  format: yaml
  label: Circuit Orders API
  slug: getcircuit-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcircuit-com/openapi/getcircuit-com-orders-api-openapi.yml
- filename: getcircuit-com-pickup-locations-api-openapi.yml
  format: yaml
  label: Circuit Pickup Locations API
  slug: getcircuit-com-pickup-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcircuit-com/openapi/getcircuit-com-pickup-locations-api-openapi.yml
- filename: getcircuit-com-plans-api-openapi.yml
  format: yaml
  label: Circuit Plans API
  slug: getcircuit-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcircuit-com/openapi/getcircuit-com-plans-api-openapi.yml
- filename: getcircuit-com-routes-api-openapi.yml
  format: yaml
  label: Circuit Routes API
  slug: getcircuit-com-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcircuit-com/openapi/getcircuit-com-routes-api-openapi.yml
- filename: getcircuit-com-stops-api-openapi.yml
  format: yaml
  label: Circuit Stops API
  slug: getcircuit-com-stops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcircuit-com/openapi/getcircuit-com-stops-api-openapi.yml
- filename: getcircuit-com-team-api-openapi.yml
  format: yaml
  label: Circuit Team API
  slug: getcircuit-com-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcircuit-com/openapi/getcircuit-com-team-api-openapi.yml
- filename: getcircuit-com-unassigned-stops-api-openapi.yml
  format: yaml
  label: Circuit Unassigned Stops API
  slug: getcircuit-com-unassigned-stops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcircuit-com/openapi/getcircuit-com-unassigned-stops-api-openapi.yml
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
  domain: spoke.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
  - twilio
hosts:
- cert_expires: Mar  5 08:34:35 2027 GMT
  host: spoke.com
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
- cert_expires: Feb 27 12:37:28 2027 GMT
  host: api.spoke.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Circuit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Circuit, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Circuit
provider_slug: getcircuit-com
slug: getcircuit-com-domain-security
source_filename: getcircuit-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spoke.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 08:34:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.spoke.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 12:37:28 2027 GMT\n  hsts: null\ndomains:\n- domain: spoke.com\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getcircuit-com/security/getcircuit-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Logistics
- Delivery
- Platform
---
