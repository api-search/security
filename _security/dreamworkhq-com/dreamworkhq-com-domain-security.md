---
api_specs:
- filename: dreamworkhq-com-openapi-generated.yml
  format: yaml
  label: Dreamwork API
  slug: dreamworkhq-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamworkhq-com/openapi/_ae-authored/dreamworkhq-com-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dreamworkhq.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Mar 12 12:11:16 2027 GMT
  host: dreamworkhq.com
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
- cert_expires: Mar 12 12:11:16 2027 GMT
  host: www.dreamworkhq.com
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
- cert_expires: Mar 14 17:24:38 2027 GMT
  host: api.dreamworkhq.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dreamwork Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dreamwork, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Dreamwork
provider_slug: dreamworkhq-com
slug: dreamworkhq-com-domain-security
source_filename: dreamworkhq-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dreamworkhq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 12:11:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.dreamworkhq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 12:11:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.dreamworkhq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 17:24:38 2027 GMT\n  hsts: null\ndomains:\n- domain: dreamworkhq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 3\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dreamworkhq-com/security/dreamworkhq-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Job Search
- Automation
- Tech Career
- Platform
---
