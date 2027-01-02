---
api_specs:
- filename: twelvelabs-analyze-api-openapi.yml
  format: yaml
  label: TwelveLabs Analyze API
  slug: twelvelabs-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvelabs/openapi/twelvelabs-analyze-api-openapi.yml
- filename: twelvelabs-embed-api-openapi.yml
  format: yaml
  label: TwelveLabs Embed API
  slug: twelvelabs-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvelabs/openapi/twelvelabs-embed-api-openapi.yml
- filename: twelvelabs-indexes-api-openapi.yml
  format: yaml
  label: TwelveLabs Indexes API
  slug: twelvelabs-indexes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvelabs/openapi/twelvelabs-indexes-api-openapi.yml
- filename: twelvelabs-search-api-openapi.yml
  format: yaml
  label: TwelveLabs Search API
  slug: twelvelabs-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvelabs/openapi/twelvelabs-search-api-openapi.yml
- filename: twelvelabs-tasks-api-openapi.yml
  format: yaml
  label: TwelveLabs Tasks API
  slug: twelvelabs-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvelabs/openapi/twelvelabs-tasks-api-openapi.yml
- filename: twelvelabs-videos-api-openapi.yml
  format: yaml
  label: TwelveLabs Videos API
  slug: twelvelabs-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvelabs/openapi/twelvelabs-videos-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: twelvelabs.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - google
  - miro
  - notion
  - openai
  - postman
  - stripe
hosts:
- cert_expires: Jun 11 05:46:00 2027 GMT
  host: www.twelvelabs.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 00:39:29 2027 GMT
  host: docs.twelvelabs.io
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
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: api.twelvelabs.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TwelveLabs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TwelveLabs, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: TwelveLabs
provider_slug: twelvelabs
slug: twelvelabs-domain-security
source_filename: twelvelabs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.twelvelabs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 05:46:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.twelvelabs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 00:39:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.twelvelabs.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: twelvelabs.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue\
  \ \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - google\n  - miro\n  - notion\n  - openai\n  - postman\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/twelvelabs/security/twelvelabs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Video Understanding
- Multi-Modal
- Search
- Embeddings
- Real-Time
---
