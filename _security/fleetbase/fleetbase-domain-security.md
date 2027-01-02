---
api_specs:
- filename: fleetbase-contacts-api-openapi.yml
  format: yaml
  label: Fleetbase Contacts API
  slug: fleetbase-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetbase/openapi/fleetbase-contacts-api-openapi.yml
- filename: fleetbase-drivers-api-openapi.yml
  format: yaml
  label: Fleetbase Drivers API
  slug: fleetbase-drivers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetbase/openapi/fleetbase-drivers-api-openapi.yml
- filename: fleetbase-fleets-api-openapi.yml
  format: yaml
  label: Fleetbase Fleets API
  slug: fleetbase-fleets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetbase/openapi/fleetbase-fleets-api-openapi.yml
- filename: fleetbase-orders-api-openapi.yml
  format: yaml
  label: Fleetbase Orders API
  slug: fleetbase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetbase/openapi/fleetbase-orders-api-openapi.yml
- filename: fleetbase-places-api-openapi.yml
  format: yaml
  label: Fleetbase Places API
  slug: fleetbase-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetbase/openapi/fleetbase-places-api-openapi.yml
- filename: fleetbase-service-rates-api-openapi.yml
  format: yaml
  label: Fleetbase Service Rates API
  slug: fleetbase-service-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetbase/openapi/fleetbase-service-rates-api-openapi.yml
- filename: fleetbase-tracking-api-openapi.yml
  format: yaml
  label: Fleetbase Tracking API
  slug: fleetbase-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetbase/openapi/fleetbase-tracking-api-openapi.yml
- filename: fleetbase-vehicles-api-openapi.yml
  format: yaml
  label: Fleetbase Vehicles API
  slug: fleetbase-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetbase/openapi/fleetbase-vehicles-api-openapi.yml
- filename: fleetbase-webhooks-api-openapi.yml
  format: yaml
  label: Fleetbase Webhooks API
  slug: fleetbase-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetbase/openapi/fleetbase-webhooks-api-openapi.yml
- filename: fleetbase-zones-api-openapi.yml
  format: yaml
  label: Fleetbase Zones API
  slug: fleetbase-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetbase/openapi/fleetbase-zones-api-openapi.yml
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
  domain: fleetbase.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 10 07:31:08 2027 GMT
  host: www.fleetbase.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 21:39:17 2027 GMT
  host: docs.fleetbase.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: api.fleetbase.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Fleetbase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fleetbase, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Fleetbase
provider_slug: fleetbase
slug: fleetbase-domain-security
source_filename: fleetbase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fleetbase.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 07:31:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.fleetbase.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 21:39:17 2027 GMT\n  hsts: false\n- host: api.fleetbase.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: fleetbase.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fleetbase/security/fleetbase-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Logistics
- Fleet Management
- Supply Chain
- Last Mile Delivery
- Open Source
---
