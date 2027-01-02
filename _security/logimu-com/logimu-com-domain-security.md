---
api_specs:
- filename: logimu-com-coding-agents-json-api-openapi.yml
  format: yaml
  label: logimu-com Coding Agents.json API
  slug: logimu-com-coding-agents-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logimu-com/openapi/logimu-com-coding-agents-json-api-openapi.yml
- filename: logimu-com-deprecations-json-api-openapi.yml
  format: yaml
  label: logimu-com Deprecations.json API
  slug: logimu-com-deprecations-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logimu-com/openapi/logimu-com-deprecations-json-api-openapi.yml
- filename: logimu-com-rankings-json-api-openapi.yml
  format: yaml
  label: logimu-com Rankings.json API
  slug: logimu-com-rankings-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logimu-com/openapi/logimu-com-rankings-json-api-openapi.yml
- filename: logimu-com-subscribe-api-openapi.yml
  format: yaml
  label: logimu-com Subscribe API
  slug: logimu-com-subscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logimu-com/openapi/logimu-com-subscribe-api-openapi.yml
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
  domain: logimu.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: llmlatency.dev
    published: true
  dnssec: true
  dnssec_validated: true
  domain: llmlatency.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 18:19:05 2027 GMT
  host: logimu.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 18:42:03 2027 GMT
  host: api.logimu.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 15:32:29 2027 GMT
  host: llmlatency.dev
  hsts: true
  hsts_max_age: 15552000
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
name: logimu-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for logimu-com, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: logimu-com
provider_slug: logimu-com
slug: logimu-com-domain-security
source_filename: logimu-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: logimu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 18:19:05 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.logimu.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 18:42:03 2027 GMT\n  hsts: null\n- host: llmlatency.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 15:32:29 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: logimu.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: llmlatency.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: llmlatency.dev\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/logimu-com/security/logimu-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- E-Commerce
- Data API
- Amazon
- Walmart
---
