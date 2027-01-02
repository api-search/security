---
api_specs:
- filename: clawdbot-clawdbot-api-api-openapi.yml
  format: yaml
  label: Clawdbot Clawdbot API
  slug: clawdbot-clawdbot-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clawdbot/openapi/clawdbot-clawdbot-api-api-openapi.yml
- filename: clawdbot-npm-api-openapi.yml
  format: yaml
  label: Clawdbot Npm API
  slug: clawdbot-npm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clawdbot/openapi/clawdbot-npm-api-openapi.yml
- filename: clawdbot-packages-api-openapi.yml
  format: yaml
  label: Clawdbot Packages API
  slug: clawdbot-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clawdbot/openapi/clawdbot-packages-api-openapi.yml
- filename: clawdbot-plugins-api-openapi.yml
  format: yaml
  label: Clawdbot Plugins API
  slug: clawdbot-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clawdbot/openapi/clawdbot-plugins-api-openapi.yml
- filename: clawdbot-skills-api-openapi.yml
  format: yaml
  label: Clawdbot Skills API
  slug: clawdbot-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clawdbot/openapi/clawdbot-skills-api-openapi.yml
- filename: clawdbot-transfers-api-openapi.yml
  format: yaml
  label: Clawdbot Transfers API
  slug: clawdbot-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clawdbot/openapi/clawdbot-transfers-api-openapi.yml
- filename: clawdbot-users-api-openapi.yml
  format: yaml
  label: Clawdbot Users API
  slug: clawdbot-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clawdbot/openapi/clawdbot-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: openclaw.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: clawhub.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  8 20:29:49 2027 GMT
  host: openclaw.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 08:10:36 2027 GMT
  host: docs.openclaw.ai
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
- cert_expires: Mar  5 01:39:25 2027 GMT
  host: clawhub.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Clawdbot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clawdbot, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Clawdbot
provider_slug: clawdbot
slug: clawdbot-domain-security
source_filename: clawdbot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openclaw.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 20:29:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.openclaw.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 08:10:36 2027 GMT\n  hsts: false\n- host: clawhub.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 01:39:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: openclaw.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: clawhub.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clawdbot/security/clawdbot-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Artificial Intelligence
- Open Source
- Personal Assistant
- Automation
---
