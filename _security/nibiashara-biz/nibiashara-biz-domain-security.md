---
api_specs:
- filename: nibiashara-biz-africa-fx-data-api-openapi.yml
  format: yaml
  label: Ni Biashara Africa FX data API
  slug: nibiashara-biz-africa-fx-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibiashara-biz/openapi/nibiashara-biz-africa-fx-data-api-openapi.yml
- filename: nibiashara-biz-agent-identity-api-openapi.yml
  format: yaml
  label: Ni Biashara Agent identity API
  slug: nibiashara-biz-agent-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibiashara-biz/openapi/nibiashara-biz-agent-identity-api-openapi.yml
- filename: nibiashara-biz-discovery-api-openapi.yml
  format: yaml
  label: Ni Biashara Discovery API
  slug: nibiashara-biz-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibiashara-biz/openapi/nibiashara-biz-discovery-api-openapi.yml
- filename: nibiashara-biz-free-tools-api-openapi.yml
  format: yaml
  label: Ni Biashara Free tools API
  slug: nibiashara-biz-free-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibiashara-biz/openapi/nibiashara-biz-free-tools-api-openapi.yml
- filename: nibiashara-biz-services-api-openapi.yml
  format: yaml
  label: Ni Biashara Services API
  slug: nibiashara-biz-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nibiashara-biz/openapi/nibiashara-biz-services-api-openapi.yml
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
      target: agents.nibiashara.biz
    published: true
  dnssec: true
  dnssec_validated: true
  domain: nibiashara.biz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb 23 19:47:53 2027 GMT
  host: nibiashara.biz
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
- cert_expires: Jan 18 19:43:55 2027 GMT
  host: agents.nibiashara.biz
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Ni Biashara Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ni Biashara, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Ni Biashara
provider_slug: nibiashara-biz
slug: nibiashara-biz-domain-security
source_filename: nibiashara-biz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nibiashara.biz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 19:47:53 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: agents.nibiashara.biz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 19:43:55 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: nibiashara.biz\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n\
  \    - target: agents.nibiashara.biz\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/nibiashara-biz/security/nibiashara-biz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Automation
- Small Business
- Software-as-a-Service
- Africa
---
