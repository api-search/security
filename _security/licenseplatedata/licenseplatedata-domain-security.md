---
api_specs:
- filename: licenseplatedata-images-api-openapi.yml
  format: yaml
  label: LicensePlateData Images API
  slug: licenseplatedata-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licenseplatedata/openapi/licenseplatedata-images-api-openapi.yml
- filename: licenseplatedata-plate-api-openapi.yml
  format: yaml
  label: LicensePlateData Plate API
  slug: licenseplatedata-plate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licenseplatedata/openapi/licenseplatedata-plate-api-openapi.yml
- filename: licenseplatedata-vin-api-openapi.yml
  format: yaml
  label: LicensePlateData VIN API
  slug: licenseplatedata-vin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/licenseplatedata/openapi/licenseplatedata-vin-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: licenseplatedata.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb  9 23:27:50 2027 GMT
  host: licenseplatedata.com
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
- cert_expires: Feb  9 23:27:50 2027 GMT
  host: api.licenseplatedata.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: LicensePlateData Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LicensePlateData, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: LicensePlateData
provider_slug: licenseplatedata
slug: licenseplatedata-domain-security
source_filename: licenseplatedata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: licenseplatedata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 23:27:50 2027 GMT\n  hsts: false\n- host: api.licenseplatedata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 23:27:50 2027 GMT\n  hsts: null\ndomains:\n- domain: licenseplatedata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/licenseplatedata/security/licenseplatedata-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Vehicles
- License Plates
- VIN
- Automotive
- Plate Lookup
- VIN Decoding
---
