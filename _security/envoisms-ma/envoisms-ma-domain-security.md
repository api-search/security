---
api_specs:
- filename: envoisms-ma-api-openapi.json
  format: json
  label: EnvoiSMS API API
  slug: envoisms-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoisms-ma/openapi/_original/envoisms-ma-api-openapi.json
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: envoisms.ma
    published: true
  dnssec: true
  dnssec_validated: false
  domain: envoisms.ma
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb  9 21:35:25 2027 GMT
  host: envoisms.ma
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
- cert_expires: Feb 20 10:00:55 2027 GMT
  host: api.envoisms.ma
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
name: envoisms-ma Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for envoisms-ma, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: envoisms-ma
provider_slug: envoisms-ma
slug: envoisms-ma-domain-security
source_filename: envoisms-ma-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: envoisms.ma\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 21:35:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.envoisms.ma\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 10:00:55 2027 GMT\n  hsts: null\ndomains:\n- domain: envoisms.ma\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: envoisms.ma\n    \
  \  alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/envoisms-ma/security/envoisms-ma-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- SMS
- WhatsApp
- Messaging
- Morocco
- CPaaS
---
