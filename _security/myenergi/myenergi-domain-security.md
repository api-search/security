---
api_specs:
- filename: myenergi-command-api-openapi.yml
  format: yaml
  label: myenergi Command API
  slug: myenergi-command-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myenergi/openapi/myenergi-command-api-openapi.yml
- filename: myenergi-device-api-openapi.yml
  format: yaml
  label: myenergi Device API
  slug: myenergi-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myenergi/openapi/myenergi-device-api-openapi.yml
- filename: myenergi-device-settings-api-openapi.yml
  format: yaml
  label: myenergi Device settings API
  slug: myenergi-device-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myenergi/openapi/myenergi-device-settings-api-openapi.yml
- filename: myenergi-devices-api-openapi.yml
  format: yaml
  label: myenergi Devices API
  slug: myenergi-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myenergi/openapi/myenergi-devices-api-openapi.yml
- filename: myenergi-gridpay-api-openapi.yml
  format: yaml
  label: myenergi Grid Pay API
  slug: myenergi-gridpay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myenergi/openapi/myenergi-gridpay-api-openapi.yml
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
  domain: myenergi.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - atlassian
  - google
  - slack
  - stripe
hosts:
- cert_expires: Jun  9 01:49:56 2027 GMT
  host: www.myenergi.com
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
- cert_expires: Feb 13 23:39:58 2027 GMT
  host: support.myenergi.com
  hsts: true
  hsts_max_age: 259200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: api.myenergi.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: myenergi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for myenergi, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: myenergi
provider_slug: myenergi
slug: myenergi-domain-security
source_filename: myenergi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.myenergi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  9 01:49:56 2027 GMT\n  hsts: false\n- host: support.myenergi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:39:58 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\n- host: api.myenergi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: myenergi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - google\n  - slack\n  - stripe\n  mx: 2\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/myenergi/security/myenergi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Renewable Energy
- EV Charging
- Solar
- Battery Storage
---
