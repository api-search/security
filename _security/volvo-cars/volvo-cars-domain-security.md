---
api_specs:
- filename: openapi.yaml
  format: yaml
  label: Volvo Cars Connected Vehicle API
  slug: volvo-cars-connected-vehicle-api
  spec_type: OpenAPI
  url: https://developer.volvocars.com/apis/connected-vehicle/v2/specification/
- filename: openapi.yaml
  format: yaml
  label: Volvo Cars Energy API
  slug: volvo-cars-energy-api
  spec_type: OpenAPI
  url: https://developer.volvocars.com/apis/energy/v2/specification/
- filename: openapi.yaml
  format: yaml
  label: Volvo Cars Location API
  slug: volvo-cars-location-api
  spec_type: OpenAPI
  url: https://developer.volvocars.com/apis/location/v1/specification/
- filename: volvo-cars-openapi-generated.yml
  format: yaml
  label: Volvo Cars API
  slug: volvo-cars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volvo-cars/openapi/_ae-authored/volvo-cars-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: volvocars.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - openai
  - stripe
hosts:
- cert_expires: Feb 23 02:43:54 2027 GMT
  host: volvocars.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 02:23:14 2027 GMT
  host: developer.volvocars.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 23:59:59 2027 GMT
  host: api.volvocars.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Volvo Cars Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Volvo Cars, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Volvo Cars
provider_slug: volvo-cars
slug: volvo-cars-domain-security
source_filename: volvo-cars-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: volvocars.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 02:43:54 2027 GMT\n  hsts: null\n- host: developer.volvocars.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 02:23:14 2027 GMT\n  hsts: null\n- host: api.volvocars.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: volvocars.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - openai\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/volvo-cars/security/volvo-cars-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Automotive
- Connected Vehicles
- Electric Vehicles
- Telematics
- Android Automotive
- OEM
- Mobility
- Sweden
---
