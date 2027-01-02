---
api_specs:
- filename: exniche-com-check-api-openapi.yml
  format: yaml
  label: exNiche Check API
  slug: exniche-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exniche-com/openapi/exniche-com-check-api-openapi.yml
- filename: exniche-com-gaps-api-openapi.yml
  format: yaml
  label: exNiche Gaps API
  slug: exniche-com-gaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exniche-com/openapi/exniche-com-gaps-api-openapi.yml
- filename: exniche-com-keys-api-openapi.yml
  format: yaml
  label: exNiche Keys API
  slug: exniche-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exniche-com/openapi/exniche-com-keys-api-openapi.yml
- filename: exniche-com-live-api-openapi.yml
  format: yaml
  label: exNiche Live API
  slug: exniche-com-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exniche-com/openapi/exniche-com-live-api-openapi.yml
- filename: exniche-com-requests-api-openapi.yml
  format: yaml
  label: exNiche Requests API
  slug: exniche-com-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exniche-com/openapi/exniche-com-requests-api-openapi.yml
- filename: exniche-com-retailers-api-openapi.yml
  format: yaml
  label: exNiche Retailers API
  slug: exniche-com-retailers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exniche-com/openapi/exniche-com-retailers-api-openapi.yml
- filename: exniche-com-search-api-openapi.yml
  format: yaml
  label: exNiche Search API
  slug: exniche-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exniche-com/openapi/exniche-com-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: exniche.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 22 07:53:50 2027 GMT
  host: exniche.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: exNiche Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for exNiche, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: exNiche
provider_slug: exniche-com
slug: exniche-com-domain-security
source_filename: exniche-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: exniche.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 07:53:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: exniche.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/exniche-com/security/exniche-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Shopping
- Product Search
- E-Commerce
- Price Tracking
- AI Agents
- MCP
- Retail
---
