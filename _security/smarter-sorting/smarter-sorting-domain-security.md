---
api_specs:
- filename: smarter-sorting-api-api-openapi.yml
  format: yaml
  label: Smarter Sorting Api(.*) API
  slug: smarter-sorting-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarter-sorting/openapi/smarter-sorting-api-api-openapi.yml
- filename: smarter-sorting-assets-api-openapi.yml
  format: yaml
  label: Smarter Sorting Assets(.*) API
  slug: smarter-sorting-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarter-sorting/openapi/smarter-sorting-assets-api-openapi.yml
- filename: smarter-sorting-docs-api-openapi.yml
  format: yaml
  label: Smarter Sorting Docs(.*) API
  slug: smarter-sorting-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarter-sorting/openapi/smarter-sorting-docs-api-openapi.yml
- filename: smarter-sorting-products-api-openapi.yml
  format: yaml
  label: Smarter Sorting Products API
  slug: smarter-sorting-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarter-sorting/openapi/smarter-sorting-products-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: smartersorting.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - dropbox
  - google
  - stripe
hosts:
- cert_expires: Jan 31 19:03:48 2027 GMT
  host: www.smartersorting.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 00:03:41 2027 GMT
  host: api.smartersorting.com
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
name: Smarter Sorting Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Smarter Sorting, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Smarter Sorting
provider_slug: smarter-sorting
slug: smarter-sorting-domain-security
source_filename: smarter-sorting-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.smartersorting.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 19:03:48 2027 GMT\n  hsts: false\n- host: api.smartersorting.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 00:03:41 2027 GMT\n  hsts: null\ndomains:\n- domain: smartersorting.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - dropbox\n  - google\n  - stripe\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smarter-sorting/security/smarter-sorting-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Product Data
- Regulatory Compliance
- Hazardous Waste
- Retail
- Consumer Goods
- Supply Chain
- Sustainability
- Dangerous Goods
- Product Classification
---
