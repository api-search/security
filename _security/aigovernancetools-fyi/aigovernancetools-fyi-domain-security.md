---
api_specs:
- filename: aigovernancetools-fyi-academy-api-openapi.yml
  format: yaml
  label: AIGovernanceTools Academy API
  slug: aigovernancetools-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aigovernancetools-fyi/openapi/aigovernancetools-fyi-academy-api-openapi.yml
- filename: aigovernancetools-fyi-admin-api-openapi.yml
  format: yaml
  label: AIGovernanceTools Admin API
  slug: aigovernancetools-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aigovernancetools-fyi/openapi/aigovernancetools-fyi-admin-api-openapi.yml
- filename: aigovernancetools-fyi-categories-api-openapi.yml
  format: yaml
  label: AIGovernanceTools Categories API
  slug: aigovernancetools-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aigovernancetools-fyi/openapi/aigovernancetools-fyi-categories-api-openapi.yml
- filename: aigovernancetools-fyi-certificates-api-openapi.yml
  format: yaml
  label: AIGovernanceTools Certificates API
  slug: aigovernancetools-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aigovernancetools-fyi/openapi/aigovernancetools-fyi-certificates-api-openapi.yml
- filename: aigovernancetools-fyi-listings-api-openapi.yml
  format: yaml
  label: AIGovernanceTools Listings API
  slug: aigovernancetools-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aigovernancetools-fyi/openapi/aigovernancetools-fyi-listings-api-openapi.yml
- filename: aigovernancetools-fyi-places-api-openapi.yml
  format: yaml
  label: AIGovernanceTools Places API
  slug: aigovernancetools-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aigovernancetools-fyi/openapi/aigovernancetools-fyi-places-api-openapi.yml
- filename: aigovernancetools-fyi-product-categories-api-openapi.yml
  format: yaml
  label: AIGovernanceTools Product Categories API
  slug: aigovernancetools-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aigovernancetools-fyi/openapi/aigovernancetools-fyi-product-categories-api-openapi.yml
- filename: aigovernancetools-fyi-products-api-openapi.yml
  format: yaml
  label: AIGovernanceTools Products API
  slug: aigovernancetools-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aigovernancetools-fyi/openapi/aigovernancetools-fyi-products-api-openapi.yml
- filename: aigovernancetools-fyi-sources-api-openapi.yml
  format: yaml
  label: AIGovernanceTools Sources API
  slug: aigovernancetools-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aigovernancetools-fyi/openapi/aigovernancetools-fyi-sources-api-openapi.yml
- filename: aigovernancetools-fyi-sponsor-api-openapi.yml
  format: yaml
  label: AIGovernanceTools Sponsor API
  slug: aigovernancetools-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aigovernancetools-fyi/openapi/aigovernancetools-fyi-sponsor-api-openapi.yml
- filename: aigovernancetools-fyi-stats-api-openapi.yml
  format: yaml
  label: AIGovernanceTools Stats API
  slug: aigovernancetools-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aigovernancetools-fyi/openapi/aigovernancetools-fyi-stats-api-openapi.yml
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
  domain: aigovernancetools.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 21:12:43 2027 GMT
  host: aigovernancetools.fyi
  hsts: true
  hsts_max_age: 63072000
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
name: AIGovernanceTools Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AIGovernanceTools, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AIGovernanceTools
provider_slug: aigovernancetools-fyi
slug: aigovernancetools-fyi-domain-security
source_filename: aigovernancetools-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aigovernancetools.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 21:12:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: aigovernancetools.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aigovernancetools-fyi/security/aigovernancetools-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
