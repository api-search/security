---
api_specs:
- filename: openapi.json
  format: json
  label: BlackLabel Public Evidence API
  slug: blacklabel-public-evidence-api
  spec_type: OpenAPI
  url: https://blacklabeltec.com/openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - http/1.1
      target: blacklabeltec.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: blacklabeltec.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb  3 12:11:27 2027 GMT
  host: blacklabeltec.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: blacklabeltec-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for blacklabeltec-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: blacklabeltec-com
provider_slug: blacklabeltec-com
slug: blacklabeltec-com-domain-security
source_filename: blacklabeltec-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blacklabeltec.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 12:11:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: blacklabeltec.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: blacklabeltec.com\n      alpn:\n      - h2\n      - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/blacklabeltec-com/security/blacklabeltec-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Software
- Artificial Intelligence
- Automation
- Cybersecurity
- Custom Software
---
