---
api_specs:
- filename: vascue-io-agent-documents-api-openapi.yml
  format: yaml
  label: Vascue Agent Documents API
  slug: vascue-io-agent-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vascue-io/openapi/vascue-io-agent-documents-api-openapi.yml
- filename: vascue-io-crawl-api-openapi.yml
  format: yaml
  label: Vascue Crawl API
  slug: vascue-io-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vascue-io/openapi/vascue-io-crawl-api-openapi.yml
- filename: vascue-io-discovery-api-openapi.yml
  format: yaml
  label: Vascue Discovery API
  slug: vascue-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vascue-io/openapi/vascue-io-discovery-api-openapi.yml
- filename: vascue-io-pages-api-openapi.yml
  format: yaml
  label: Vascue Pages API
  slug: vascue-io-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vascue-io/openapi/vascue-io-pages-api-openapi.yml
description: ''
domains:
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
      - h3
      target: vascue.io
    published: true
  dnssec: true
  dnssec_validated: true
  domain: vascue.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar  2 05:13:54 2027 GMT
  host: vascue.io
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
- cert_expires: Mar  9 09:33:58 2027 GMT
  host: www.vascue.io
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
name: Vascue Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vascue, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Vascue
provider_slug: vascue-io
slug: vascue-io-domain-security
source_filename: vascue-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vascue.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 05:13:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.vascue.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 09:33:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vascue.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n\
  \    - target: vascue.io\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/vascue-io/security/vascue-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Healthcare
- Artificial Intelligence
- Automation
- Platform
---
