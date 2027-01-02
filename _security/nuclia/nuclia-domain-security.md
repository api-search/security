---
api_specs:
- filename: nuclia-ask-api-openapi.yml
  format: yaml
  label: Nuclia Ask API
  slug: nuclia-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuclia/openapi/nuclia-ask-api-openapi.yml
- filename: nuclia-knowledge-boxes-api-openapi.yml
  format: yaml
  label: Nuclia Knowledge Boxes API
  slug: nuclia-knowledge-boxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuclia/openapi/nuclia-knowledge-boxes-api-openapi.yml
- filename: nuclia-predict-api-openapi.yml
  format: yaml
  label: Nuclia Predict API
  slug: nuclia-predict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuclia/openapi/nuclia-predict-api-openapi.yml
- filename: nuclia-resources-api-openapi.yml
  format: yaml
  label: Nuclia Resources API
  slug: nuclia-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuclia/openapi/nuclia-resources-api-openapi.yml
- filename: nuclia-search-api-openapi.yml
  format: yaml
  label: Nuclia Search API
  slug: nuclia-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuclia/openapi/nuclia-search-api-openapi.yml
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
  domain: nuclia.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nuclia.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  1 11:45:34 2027 GMT
  host: nuclia.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 29 00:04:35 2027 GMT
  host: docs.nuclia.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nuclia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nuclia, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nuclia
provider_slug: nuclia
slug: nuclia-domain-security
source_filename: nuclia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nuclia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 11:45:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.nuclia.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 00:04:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nuclia.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: nuclia.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nuclia/security/nuclia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- RAG
- Search
- Knowledge Base
- Unstructured Data
- Real-Time
---
