---
api_specs:
- filename: balena-applications-api-openapi.yml
  format: yaml
  label: Balena Applications API
  slug: balena-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balena/openapi/balena-applications-api-openapi.yml
- filename: balena-device-tags-api-openapi.yml
  format: yaml
  label: Balena Device Tags API
  slug: balena-device-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balena/openapi/balena-device-tags-api-openapi.yml
- filename: balena-devices-api-openapi.yml
  format: yaml
  label: Balena Devices API
  slug: balena-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balena/openapi/balena-devices-api-openapi.yml
- filename: balena-releases-api-openapi.yml
  format: yaml
  label: Balena Releases API
  slug: balena-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balena/openapi/balena-releases-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: balena.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: balena-cloud.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  7 00:08:29 2027 GMT
  host: www.balena.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 24 20:53:09 2027 GMT
  host: docs.balena.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 23:17:49 2027 GMT
  host: api.balena-cloud.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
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
name: Balena Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Balena, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Balena
provider_slug: balena
slug: balena-domain-security
source_filename: balena-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.balena.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 00:08:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.balena.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 20:53:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.balena-cloud.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 23:17:49 2027 GMT\n  hsts: null\ndomains:\n- domain: balena.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazon.com\"\n  -\
  \ 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: balena-cloud.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/balena/security/balena-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Containers
- Device Management
- Edge
- Embedded Linux
- Fleet Management
- IoT
- OTA
- Provisioning
- Releases
---
