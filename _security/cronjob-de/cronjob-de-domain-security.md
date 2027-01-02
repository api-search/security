---
api_specs:
- filename: cronjob-de-benachrichtigungen-api-openapi.yml
  format: yaml
  label: Cronjob.de Benachrichtigungen API
  slug: cronjob-de-benachrichtigungen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cronjob-de/openapi/cronjob-de-benachrichtigungen-api-openapi.yml
- filename: cronjob-de-cronjobs-und-heartbeats-api-openapi.yml
  format: yaml
  label: Cronjob.de Cronjobs und Heartbeats API
  slug: cronjob-de-cronjobs-und-heartbeats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cronjob-de/openapi/cronjob-de-cronjobs-und-heartbeats-api-openapi.yml
- filename: cronjob-de-server-berwachung-und-ssl-api-openapi.yml
  format: yaml
  label: Cronjob.de Serverüberwachung und SSL API
  slug: cronjob-de-server-berwachung-und-ssl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cronjob-de/openapi/cronjob-de-server-berwachung-und-ssl-api-openapi.yml
- filename: cronjob-de-statusseiten-api-openapi.yml
  format: yaml
  label: Cronjob.de Statusseiten API
  slug: cronjob-de-statusseiten-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cronjob-de/openapi/cronjob-de-statusseiten-api-openapi.yml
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
  domain: cronjob.de
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 07:30:02 2027 GMT
  host: cronjob.de
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  3 07:30:02 2027 GMT
  host: www.cronjob.de
  hsts: true
  hsts_max_age: 31536000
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
name: Cronjob.de Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cronjob.de, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cronjob.de
provider_slug: cronjob-de
slug: cronjob-de-domain-security
source_filename: cronjob-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cronjob.de\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 07:30:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.cronjob.de\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 07:30:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cronjob.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cronjob-de/security/cronjob-de-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cronjob
- Scheduling
- Automation
- EU-hosted
---
