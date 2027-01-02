---
api_specs:
- filename: fetchai-hosting-v1-api-openapi.yml
  format: yaml
  label: Fetchai Hosting v1 API
  slug: fetchai-hosting-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchai/openapi/fetchai-hosting-v1-api-openapi.yml
- filename: fetchai-hosting-v2-api-openapi.yml
  format: yaml
  label: Fetchai Hosting v2 API
  slug: fetchai-hosting-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchai/openapi/fetchai-hosting-v2-api-openapi.yml
- filename: fetchai-internal-api-openapi.yml
  format: yaml
  label: Fetchai Internal API
  slug: fetchai-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchai/openapi/fetchai-internal-api-openapi.yml
- filename: fetchai-search-api-openapi.yml
  format: yaml
  label: Fetchai Search API
  slug: fetchai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchai/openapi/fetchai-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fetch.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agentverse.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 23:44:36 2027 GMT
  host: www.fetch.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 14:56:55 2027 GMT
  host: agentverse.ai
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fetchai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fetchai, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Fetchai
provider_slug: fetchai
slug: fetchai-domain-security
source_filename: fetchai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fetch.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:44:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: agentverse.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 14:56:55 2027 GMT\n  hsts: null\ndomains:\n- domain: fetch.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: agentverse.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n \
  \ - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fetchai/security/fetchai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Blockchain
- Decentralized
- Autonomous Agents
---
