---
api_specs:
- filename: orbisearch-com-public-api-v1-api-openapi.yml
  format: yaml
  label: OrbiSearch Public API v1 API
  slug: orbisearch-com-public-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbisearch-com/openapi/orbisearch-com-public-api-v1-api-openapi.yml
- filename: orbisearch-com-unlimited-plans-api-openapi.yml
  format: yaml
  label: OrbiSearch Unlimited Plans API
  slug: orbisearch-com-unlimited-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbisearch-com/openapi/orbisearch-com-unlimited-plans-api-openapi.yml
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
  domain: orbisearch.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 07:25:55 2027 GMT
  host: orbisearch.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb 11 11:28:14 2027 GMT
  host: api.orbisearch.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OrbiSearch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OrbiSearch, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: OrbiSearch
provider_slug: orbisearch-com
slug: orbisearch-com-domain-security
source_filename: orbisearch-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: orbisearch.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 07:25:55 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.orbisearch.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 11:28:14 2027 GMT\n  hsts: null\ndomains:\n- domain: orbisearch.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/orbisearch-com/security/orbisearch-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email Verification
- Email Enrichment
- B2B Data
- Data Platforms
---
