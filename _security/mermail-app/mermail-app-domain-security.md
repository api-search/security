---
api_specs:
- filename: mermail-app-agent-api-openapi.yml
  format: yaml
  label: Mermail Agent API
  slug: mermail-app-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mermail-app/openapi/mermail-app-agent-api-openapi.yml
- filename: mermail-app-mermail-agent-marketplace-api-openapi.yml
  format: yaml
  label: Mermail Mermail Agent Marketplace API
  slug: mermail-app-mermail-agent-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mermail-app/openapi/mermail-app-mermail-agent-marketplace-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: console.mermail.app
    published: true
  dnssec: true
  dnssec_validated: true
  domain: mermail.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Mar  2 15:02:20 2027 GMT
  host: mermail.app
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Mar  4 21:52:29 2027 GMT
  host: docs.mermail.app
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 29 20:58:23 2027 GMT
  host: console.mermail.app
  hsts: true
  hsts_max_age: 2592000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mermail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mermail, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Mermail
provider_slug: mermail-app
slug: mermail-app-domain-security
source_filename: mermail-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mermail.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 15:02:20 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: docs.mermail.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 21:52:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: console.mermail.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 20:58:23 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: mermail.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n\
  \  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: console.mermail.app\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/mermail-app/security/mermail-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Email
- Artificial Intelligence
- Wallets
- Automation
---
