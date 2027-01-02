---
api_specs:
- filename: national-geospatial-intelligence-agency-clock-api-openapi.yml
  format: yaml
  label: National Geospatial-Intelligence Agency Clock API
  slug: national-geospatial-intelligence-agency-clock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-geospatial-intelligence-agency/openapi/national-geospatial-intelligence-agency-clock-api-openapi.yml
- filename: national-geospatial-intelligence-agency-eopp-api-openapi.yml
  format: yaml
  label: National Geospatial-Intelligence Agency EOPP API
  slug: national-geospatial-intelligence-agency-eopp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-geospatial-intelligence-agency/openapi/national-geospatial-intelligence-agency-eopp-api-openapi.yml
- filename: national-geospatial-intelligence-agency-ephemeris-api-openapi.yml
  format: yaml
  label: National Geospatial-Intelligence Agency Ephemeris API
  slug: national-geospatial-intelligence-agency-ephemeris-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-geospatial-intelligence-agency/openapi/national-geospatial-intelligence-agency-ephemeris-api-openapi.yml
- filename: national-geospatial-intelligence-agency-orbit-api-openapi.yml
  format: yaml
  label: National Geospatial-Intelligence Agency Orbit API
  slug: national-geospatial-intelligence-agency-orbit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/national-geospatial-intelligence-agency/openapi/national-geospatial-intelligence-agency-orbit-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: nga.mil
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: May 23 15:20:31 2027 GMT
  host: www.nga.mil
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: earth-info.nga.mil
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: National Geospatial-Intelligence Agency Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for National Geospatial-Intelligence Agency, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: National Geospatial-Intelligence Agency
provider_slug: national-geospatial-intelligence-agency
slug: national-geospatial-intelligence-agency-domain-security
source_filename: national-geospatial-intelligence-agency-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nga.mil\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 23 15:20:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: earth-info.nga.mil\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: nga.mil\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/national-geospatial-intelligence-agency/security/national-geospatial-intelligence-agency-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Federal Government
- Geospatial
- Intelligence
- Defense
- Geomatics
---
