---
api_specs:
- filename: hypertrack-authentication-api-openapi.yml
  format: yaml
  label: HyperTrack Authentication API
  slug: hypertrack-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypertrack/openapi/hypertrack-authentication-api-openapi.yml
- filename: hypertrack-export-api-openapi.yml
  format: yaml
  label: HyperTrack Export API
  slug: hypertrack-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypertrack/openapi/hypertrack-export-api-openapi.yml
- filename: hypertrack-geotags-api-openapi.yml
  format: yaml
  label: HyperTrack Geotags API
  slug: hypertrack-geotags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypertrack/openapi/hypertrack-geotags-api-openapi.yml
- filename: hypertrack-nearby-api-openapi.yml
  format: yaml
  label: HyperTrack Nearby API
  slug: hypertrack-nearby-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypertrack/openapi/hypertrack-nearby-api-openapi.yml
- filename: hypertrack-orders-api-openapi.yml
  format: yaml
  label: HyperTrack Orders API
  slug: hypertrack-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypertrack/openapi/hypertrack-orders-api-openapi.yml
- filename: hypertrack-places-api-openapi.yml
  format: yaml
  label: HyperTrack Places API
  slug: hypertrack-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypertrack/openapi/hypertrack-places-api-openapi.yml
- filename: hypertrack-tracking-api-openapi.yml
  format: yaml
  label: HyperTrack Tracking API
  slug: hypertrack-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypertrack/openapi/hypertrack-tracking-api-openapi.yml
- filename: hypertrack-visits-api-openapi.yml
  format: yaml
  label: HyperTrack Visits API
  slug: hypertrack-visits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypertrack/openapi/hypertrack-visits-api-openapi.yml
- filename: hypertrack-workerexport-api-openapi.yml
  format: yaml
  label: HyperTrack Worker Export API
  slug: hypertrack-workerexport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypertrack/openapi/hypertrack-workerexport-api-openapi.yml
- filename: hypertrack-workers-api-openapi.yml
  format: yaml
  label: HyperTrack Workers API
  slug: hypertrack-workers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypertrack/openapi/hypertrack-workers-api-openapi.yml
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
  domain: hypertrack.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
hosts:
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: hypertrack.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 22 23:59:59 2027 GMT
  host: v3.api.hypertrack.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: HyperTrack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HyperTrack, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: HyperTrack
provider_slug: hypertrack
slug: hypertrack-domain-security
source_filename: hypertrack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hypertrack.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: false\n- host: v3.api.hypertrack.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: hypertrack.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hypertrack/security/hypertrack-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Location
- Geolocation
- Tracking
- Logistics
- Last Mile Delivery
- Field Service Management
- Workforce
- Time and Attendance
- Mobile SDK
- Geofencing
- Routing
---
