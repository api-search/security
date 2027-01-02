---
api_specs:
- filename: dovemails-com-send-api-openapi.yml
  format: yaml
  label: dovemails-com Send API
  slug: dovemails-com-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dovemails-com/openapi/dovemails-com-send-api-openapi.yml
- filename: dovemails-com-status-api-openapi.yml
  format: yaml
  label: dovemails-com Status API
  slug: dovemails-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dovemails-com/openapi/dovemails-com-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dovemails.com
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications: []
hosts:
- cert_expires: Jan 25 17:36:34 2027 GMT
  host: dovemails.com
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
- cert_expires: Jan 25 17:36:34 2027 GMT
  host: app.dovemails.com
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
name: dovemails-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for dovemails-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: dovemails-com
provider_slug: dovemails-com
slug: dovemails-com-domain-security
source_filename: dovemails-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dovemails.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 17:36:34 2027 GMT\n  hsts: false\n- host: app.dovemails.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 17:36:34 2027 GMT\n  hsts: null\ndomains:\n- domain: dovemails.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dovemails-com/security/dovemails-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Email
- Software-as-a-Service
- Marketing
---
