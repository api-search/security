---
api_specs:
- filename: bithot-news-agent-api-openapi.yml
  format: yaml
  label: BITHOT Agent API
  slug: bithot-news-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bithot-news/openapi/bithot-news-agent-api-openapi.yml
- filename: bithot-news-dailies-api-openapi.yml
  format: yaml
  label: BITHOT Dailies API
  slug: bithot-news-dailies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bithot-news/openapi/bithot-news-dailies-api-openapi.yml
- filename: bithot-news-hot-topics-api-openapi.yml
  format: yaml
  label: BITHOT Hot Topics API
  slug: bithot-news-hot-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bithot-news/openapi/bithot-news-hot-topics-api-openapi.yml
- filename: bithot-news-items-api-openapi.yml
  format: yaml
  label: BITHOT Items API
  slug: bithot-news-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bithot-news/openapi/bithot-news-items-api-openapi.yml
- filename: bithot-news-monthlies-api-openapi.yml
  format: yaml
  label: BITHOT Monthlies API
  slug: bithot-news-monthlies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bithot-news/openapi/bithot-news-monthlies-api-openapi.yml
- filename: bithot-news-selected-api-openapi.yml
  format: yaml
  label: BITHOT Selected API
  slug: bithot-news-selected-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bithot-news/openapi/bithot-news-selected-api-openapi.yml
- filename: bithot-news-stories-api-openapi.yml
  format: yaml
  label: BITHOT Stories API
  slug: bithot-news-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bithot-news/openapi/bithot-news-stories-api-openapi.yml
- filename: bithot-news-weeklies-api-openapi.yml
  format: yaml
  label: BITHOT Weeklies API
  slug: bithot-news-weeklies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bithot-news/openapi/bithot-news-weeklies-api-openapi.yml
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
  domain: bithot.news
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  5 12:20:27 2027 GMT
  host: bithot.news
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BITHOT Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BITHOT, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: BITHOT
provider_slug: bithot-news
slug: bithot-news-domain-security
source_filename: bithot-news-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bithot.news\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 12:20:27 2027 GMT\n  hsts: false\ndomains:\n- domain: bithot.news\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bithot-news/security/bithot-news-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Blockchain
- Cryptocurrency
- Web3
- Memecoin
- News
---
