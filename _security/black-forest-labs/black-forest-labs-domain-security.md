---
api_specs:
- filename: black-forest-labs-utility-api-openapi.yml
  format: yaml
  label: Black Forest Labs Utility API
  slug: black-forest-labs-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/black-forest-labs/openapi/black-forest-labs-utility-api-openapi.yml
- filename: black-forest-labs-credits-api-openapi.yml
  format: yaml
  label: Black Forest Labs Credits API
  slug: black-forest-labs-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/black-forest-labs/openapi/black-forest-labs-credits-api-openapi.yml
- filename: black-forest-labs-models-api-openapi.yml
  format: yaml
  label: Black Forest Labs Models API
  slug: black-forest-labs-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/black-forest-labs/openapi/black-forest-labs-models-api-openapi.yml
- filename: black-forest-labs-editing-api-openapi.yml
  format: yaml
  label: Black Forest Labs Editing API
  slug: black-forest-labs-editing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/black-forest-labs/openapi/black-forest-labs-editing-api-openapi.yml
- filename: black-forest-labs-generation-api-openapi.yml
  format: yaml
  label: Black Forest Labs Generation API
  slug: black-forest-labs-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/black-forest-labs/openapi/black-forest-labs-generation-api-openapi.yml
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
  domain: blackforestlabs.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - notion
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bfl.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 14:50:19 2027 GMT
  host: blackforestlabs.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 28 23:59:59 2027 GMT
  host: docs.bfl.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  4 23:59:59 2027 GMT
  host: api.bfl.ai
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
name: Black Forest Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Black Forest Labs, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Black Forest Labs
provider_slug: black-forest-labs
slug: black-forest-labs-domain-security
source_filename: black-forest-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blackforestlabs.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 14:50:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.bfl.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.bfl.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: blackforestlabs.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: bfl.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/black-forest-labs/security/black-forest-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Image Generation
- Flux
- Open Weights
- BFL
---
