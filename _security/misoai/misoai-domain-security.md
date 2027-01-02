---
api_specs:
- filename: misoai-ask-apis-api-openapi.yml
  format: yaml
  label: miso.ai Ask APIs API
  slug: misoai-ask-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/misoai/openapi/misoai-ask-apis-api-openapi.yml
- filename: misoai-bulk-api-api-openapi.yml
  format: yaml
  label: miso.ai Bulk API
  slug: misoai-bulk-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/misoai/openapi/misoai-bulk-api-api-openapi.yml
- filename: misoai-experiment-apis-api-openapi.yml
  format: yaml
  label: miso.ai Experiment APIs API
  slug: misoai-experiment-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/misoai/openapi/misoai-experiment-apis-api-openapi.yml
- filename: misoai-interaction-apis-api-openapi.yml
  format: yaml
  label: miso.ai Interaction APIs API
  slug: misoai-interaction-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/misoai/openapi/misoai-interaction-apis-api-openapi.yml
- filename: misoai-product-content-apis-api-openapi.yml
  format: yaml
  label: miso.ai Product / Content APIs API
  slug: misoai-product-content-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/misoai/openapi/misoai-product-content-apis-api-openapi.yml
- filename: misoai-product-recommendations-api-openapi.yml
  format: yaml
  label: miso.ai Product Recommendations API
  slug: misoai-product-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/misoai/openapi/misoai-product-recommendations-api-openapi.yml
- filename: misoai-q-a-apis-api-openapi.yml
  format: yaml
  label: miso.ai Q&A APIs API
  slug: misoai-q-a-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/misoai/openapi/misoai-q-a-apis-api-openapi.yml
- filename: misoai-search-apis-api-openapi.yml
  format: yaml
  label: miso.ai Search APIs API
  slug: misoai-search-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/misoai/openapi/misoai-search-apis-api-openapi.yml
- filename: misoai-user-apis-api-openapi.yml
  format: yaml
  label: miso.ai User APIs API
  slug: misoai-user-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/misoai/openapi/misoai-user-apis-api-openapi.yml
- filename: misoai-user-recommendations-api-openapi.yml
  format: yaml
  label: miso.ai User Recommendations API
  slug: misoai-user-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/misoai/openapi/misoai-user-recommendations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: miso.ai
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
  - postman
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: askmiso.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: miso.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 04:07:04 2027 GMT
  host: docs.miso.ai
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
- cert_expires: May  5 23:59:59 2027 GMT
  host: api.askmiso.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: miso.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for miso.ai, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: miso.ai
provider_slug: misoai
slug: misoai-domain-security
source_filename: misoai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: miso.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.miso.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 04:07:04 2027 GMT\n  hsts: false\n- host: api.askmiso.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: miso.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n  \
  \  published: false\n- domain: askmiso.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/misoai/security/misoai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Search
- Recommendations
- Personalization
- Semantic Search
- LLM
- Question Answering
- Publishing
- Media
- Retail
- E-Commerce
- Developers
---
