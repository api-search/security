---
api_specs:
- filename: kagi-extract-api-openapi.yml
  format: yaml
  label: Kagi Extract API
  slug: kagi-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kagi/openapi/kagi-extract-api-openapi.yml
- filename: kagi-search-api-openapi.yml
  format: yaml
  label: Kagi Search API
  slug: kagi-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kagi/openapi/kagi-search-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: kagi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Jan 22 17:38:09 2027 GMT
  host: kagi.com
  hsts: true
  hsts_max_age: 15724800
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
- cert_expires: Jan 22 17:38:09 2027 GMT
  host: help.kagi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Kagi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kagi, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Kagi
provider_slug: kagi
slug: kagi-domain-security
source_filename: kagi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kagi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 17:38:09 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\n- host: help.kagi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 17:38:09 2027 GMT\n  hsts: false\ndomains:\n- domain: kagi.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kagi/security/kagi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Search
- Premium Search
- AI Search
- Summarization
- FastGPT
- Data Enrichment
- OpenAPI
- Pay-per-use
- Privacy
- LLM
- Web Index
---
