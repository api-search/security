---
api_specs:
- filename: myshiptracking-account-api-openapi.yml
  format: yaml
  label: MyShipTracking Account API
  slug: myshiptracking-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myshiptracking/openapi/myshiptracking-account-api-openapi.yml
- filename: myshiptracking-ports-api-openapi.yml
  format: yaml
  label: MyShipTracking Ports API
  slug: myshiptracking-ports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myshiptracking/openapi/myshiptracking-ports-api-openapi.yml
- filename: myshiptracking-vessels-api-openapi.yml
  format: yaml
  label: MyShipTracking Vessels API
  slug: myshiptracking-vessels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myshiptracking/openapi/myshiptracking-vessels-api-openapi.yml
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
  domain: myshiptracking.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 04:15:57 2027 GMT
  host: www.myshiptracking.com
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
- cert_expires: Mar  8 04:15:57 2027 GMT
  host: api.myshiptracking.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MyShipTracking Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MyShipTracking, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MyShipTracking
provider_slug: myshiptracking
slug: myshiptracking-domain-security
source_filename: myshiptracking-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.myshiptracking.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 04:15:57 2027 GMT\n  hsts: null\n- host: api.myshiptracking.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 04:15:57 2027 GMT\n  hsts: false\ndomains:\n- domain: myshiptracking.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/myshiptracking/security/myshiptracking-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Vessel Tracking
- AIS
- Maritime
- Ship Tracking
- Real-Time Data
- Ships
- Port Calls
- Maritime Data
- Location
- Fleet Tracking
---
