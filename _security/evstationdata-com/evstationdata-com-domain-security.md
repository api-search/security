---
api_specs:
- filename: evstationdata-com-changes-api-openapi.yml
  format: yaml
  label: EVStationData Changes API
  slug: evstationdata-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evstationdata-com/openapi/evstationdata-com-changes-api-openapi.yml
- filename: evstationdata-com-coverage-api-openapi.yml
  format: yaml
  label: EVStationData Coverage API
  slug: evstationdata-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evstationdata-com/openapi/evstationdata-com-coverage-api-openapi.yml
- filename: evstationdata-com-export-api-openapi.yml
  format: yaml
  label: EVStationData Export API
  slug: evstationdata-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evstationdata-com/openapi/evstationdata-com-export-api-openapi.yml
- filename: evstationdata-com-stations-api-openapi.yml
  format: yaml
  label: EVStationData Stations API
  slug: evstationdata-com-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evstationdata-com/openapi/evstationdata-com-stations-api-openapi.yml
- filename: evstationdata-com-status-api-openapi.yml
  format: yaml
  label: EVStationData Status API
  slug: evstationdata-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evstationdata-com/openapi/evstationdata-com-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: evstationdata.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 06:53:29 2027 GMT
  host: evstationdata.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: EVStationData Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EVStationData, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: EVStationData
provider_slug: evstationdata-com
slug: evstationdata-com-domain-security
source_filename: evstationdata-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: evstationdata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 06:53:29 2027 GMT\n  hsts: false\ndomains:\n- domain: evstationdata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/evstationdata-com/security/evstationdata-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Electric Vehicles
- EV Charging
- Charging Stations
- Mobility
- Transportation
- Geolocation
- Mapping
---
