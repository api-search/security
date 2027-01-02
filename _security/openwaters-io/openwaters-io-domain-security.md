---
api_specs:
- filename: openwaters-io-authentication-api-openapi.yml
  format: yaml
  label: Open Waters Authentication API
  slug: openwaters-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openwaters-io/openapi/openwaters-io-authentication-api-openapi.yml
- filename: openwaters-io-contributing-api-openapi.yml
  format: yaml
  label: Open Waters Contributing API
  slug: openwaters-io-contributing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openwaters-io/openapi/openwaters-io-contributing-api-openapi.yml
- filename: openwaters-io-currents-api-openapi.yml
  format: yaml
  label: Open Waters Currents API
  slug: openwaters-io-currents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openwaters-io/openapi/openwaters-io-currents-api-openapi.yml
- filename: openwaters-io-stations-api-openapi.yml
  format: yaml
  label: Open Waters Stations API
  slug: openwaters-io-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openwaters-io/openapi/openwaters-io-stations-api-openapi.yml
- filename: openwaters-io-status-api-openapi.yml
  format: yaml
  label: Open Waters Status API
  slug: openwaters-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openwaters-io/openapi/openwaters-io-status-api-openapi.yml
- filename: openwaters-io-tides-api-openapi.yml
  format: yaml
  label: Open Waters Tides API
  slug: openwaters-io-tides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openwaters-io/openapi/openwaters-io-tides-api-openapi.yml
- filename: openwaters-io-vessels-api-openapi.yml
  format: yaml
  label: Open Waters Vessels API
  slug: openwaters-io-vessels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openwaters-io/openapi/openwaters-io-vessels-api-openapi.yml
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
  domain: openwaters.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 13:10:51 2027 GMT
  host: openwaters.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 17 15:13:05 2027 GMT
  host: ais.openwaters.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 19:15:03 2027 GMT
  host: api.openwaters.io
  hsts: true
  hsts_max_age: 15552000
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
name: Open Waters Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Open Waters, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Open Waters
provider_slug: openwaters-io
slug: openwaters-io-domain-security
source_filename: openwaters-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openwaters.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 13:10:51 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: ais.openwaters.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 15:13:05 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.openwaters.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 19:15:03 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: openwaters.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openwaters-io/security/openwaters-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Marine
- Open Source
- Data
- Navigation
---
