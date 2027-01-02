---
api_specs:
- filename: truphone-connectivity-api-openapi.yml
  format: yaml
  label: Truphone (1GLOBAL) Connectivity API
  slug: truphone-connectivity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truphone/openapi/truphone-connectivity-api-openapi.yml
- filename: truphone-devices-api-openapi.yml
  format: yaml
  label: Truphone (1GLOBAL) Devices API
  slug: truphone-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truphone/openapi/truphone-devices-api-openapi.yml
- filename: truphone-organization-api-openapi.yml
  format: yaml
  label: Truphone (1GLOBAL) Organization API
  slug: truphone-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truphone/openapi/truphone-organization-api-openapi.yml
- filename: truphone-plans-api-openapi.yml
  format: yaml
  label: Truphone (1GLOBAL) Plans API
  slug: truphone-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truphone/openapi/truphone-plans-api-openapi.yml
- filename: truphone-sims-api-openapi.yml
  format: yaml
  label: Truphone (1GLOBAL) SI Ms API
  slug: truphone-sims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truphone/openapi/truphone-sims-api-openapi.yml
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
  domain: 1global.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: truphone.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 12 12:03:42 2027 GMT
  host: www.1global.com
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
- cert_expires: Mar 11 13:52:55 2027 GMT
  host: docs.things.1global.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 12 23:59:59 2027 GMT
  host: iot.truphone.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Truphone (1GLOBAL) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Truphone (1GLOBAL), probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Truphone (1GLOBAL)
provider_slug: truphone
slug: truphone-domain-security
source_filename: truphone-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.1global.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 12:03:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.things.1global.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 13:52:55 2027 GMT\n  hsts: false\n- host: iot.truphone.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: 1global.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: truphone.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/truphone/security/truphone-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- eSIM
- IoT
- Connectivity
- SIM Management
- Telecommunications
- Mobile Network
---
