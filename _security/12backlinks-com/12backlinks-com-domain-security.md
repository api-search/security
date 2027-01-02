---
api_specs:
- filename: 12backlinks-com-account-api-openapi.yml
  format: yaml
  label: 12backlinks Account API
  slug: 12backlinks-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/12backlinks-com/openapi/12backlinks-com-account-api-openapi.yml
- filename: 12backlinks-com-analyses-api-openapi.yml
  format: yaml
  label: 12backlinks Analyses API
  slug: 12backlinks-com-analyses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/12backlinks-com/openapi/12backlinks-com-analyses-api-openapi.yml
- filename: 12backlinks-com-batches-api-openapi.yml
  format: yaml
  label: 12backlinks Batches API
  slug: 12backlinks-com-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/12backlinks-com/openapi/12backlinks-com-batches-api-openapi.yml
- filename: 12backlinks-com-link-gaps-api-openapi.yml
  format: yaml
  label: 12backlinks Link Gaps API
  slug: 12backlinks-com-link-gaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/12backlinks-com/openapi/12backlinks-com-link-gaps-api-openapi.yml
- filename: 12backlinks-com-markets-api-openapi.yml
  format: yaml
  label: 12backlinks Markets API
  slug: 12backlinks-com-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/12backlinks-com/openapi/12backlinks-com-markets-api-openapi.yml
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
  domain: 12backlinks.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 11:05:52 2027 GMT
  host: 12backlinks.com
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
name: 12backlinks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 12backlinks, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: 12backlinks
provider_slug: 12backlinks-com
slug: 12backlinks-com-domain-security
source_filename: 12backlinks-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 12backlinks.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 11:05:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: 12backlinks.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/12backlinks-com/security/12backlinks-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- SEO
- Backlinks
- Marketing
- French
---
