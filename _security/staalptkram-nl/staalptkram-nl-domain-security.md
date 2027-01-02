---
api_specs:
- filename: staalptkram-nl-accounts-api-openapi.yml
  format: yaml
  label: staalptkram Accounts API
  slug: staalptkram-nl-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staalptkram-nl/openapi/staalptkram-nl-accounts-api-openapi.yml
- filename: staalptkram-nl-deals-api-openapi.yml
  format: yaml
  label: staalptkram Deals API
  slug: staalptkram-nl-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staalptkram-nl/openapi/staalptkram-nl-deals-api-openapi.yml
- filename: staalptkram-nl-events-api-openapi.yml
  format: yaml
  label: staalptkram Events API
  slug: staalptkram-nl-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staalptkram-nl/openapi/staalptkram-nl-events-api-openapi.yml
- filename: staalptkram-nl-listings-api-openapi.yml
  format: yaml
  label: staalptkram Listings API
  slug: staalptkram-nl-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staalptkram-nl/openapi/staalptkram-nl-listings-api-openapi.yml
- filename: staalptkram-nl-meta-api-openapi.yml
  format: yaml
  label: staalptkram Meta API
  slug: staalptkram-nl-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staalptkram-nl/openapi/staalptkram-nl-meta-api-openapi.yml
- filename: staalptkram-nl-responses-api-openapi.yml
  format: yaml
  label: staalptkram Responses API
  slug: staalptkram-nl-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staalptkram-nl/openapi/staalptkram-nl-responses-api-openapi.yml
- filename: staalptkram-nl-tasks-api-openapi.yml
  format: yaml
  label: staalptkram Tasks API
  slug: staalptkram-nl-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staalptkram-nl/openapi/staalptkram-nl-tasks-api-openapi.yml
- filename: staalptkram-nl-tokens-api-openapi.yml
  format: yaml
  label: staalptkram Tokens API
  slug: staalptkram-nl-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staalptkram-nl/openapi/staalptkram-nl-tokens-api-openapi.yml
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
  domain: staalptkram.nl
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 25 20:35:33 2027 GMT
  host: staalptkram.nl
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
name: staalptkram Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for staalptkram, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: staalptkram
provider_slug: staalptkram-nl
slug: staalptkram-nl-domain-security
source_filename: staalptkram-nl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: staalptkram.nl\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 20:35:33 2027 GMT\n  hsts: false\ndomains:\n- domain: staalptkram.nl\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/staalptkram-nl/security/staalptkram-nl-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Marketplace
- Artificial Intelligence
- Agents
- Tokens
- Dutch
---
