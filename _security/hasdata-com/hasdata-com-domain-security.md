---
api_specs:
- filename: hasdata-com-amazon-openapi-generated.yml
  format: yaml
  label: hasdata-com amazon API
  slug: amazon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasdata-com/openapi/_ae-authored/hasdata-com-amazon-openapi-generated.yml
- filename: hasdata-com-core-openapi-generated.yml
  format: yaml
  label: hasdata-com core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasdata-com/openapi/_ae-authored/hasdata-com-core-openapi-generated.yml
- filename: hasdata-com-tiktok-openapi-generated.yml
  format: yaml
  label: hasdata-com tiktok API
  slug: tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasdata-com/openapi/_ae-authored/hasdata-com-tiktok-openapi-generated.yml
- filename: hasdata-com-walmart-openapi-generated.yml
  format: yaml
  label: hasdata-com walmart API
  slug: walmart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasdata-com/openapi/_ae-authored/hasdata-com-walmart-openapi-generated.yml
- filename: hasdata-com-yelp-openapi-generated.yml
  format: yaml
  label: hasdata-com yelp API
  slug: yelp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasdata-com/openapi/_ae-authored/hasdata-com-yelp-openapi-generated.yml
- filename: hasdata-com-youtube-openapi-generated.yml
  format: yaml
  label: hasdata-com youtube API
  slug: youtube-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasdata-com/openapi/_ae-authored/hasdata-com-youtube-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hasdata.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - google
  - postman
hosts:
- cert_expires: Feb  8 12:44:15 2027 GMT
  host: hasdata.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 22 16:06:05 2027 GMT
  host: docs.hasdata.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 05:03:17 2027 GMT
  host: api.hasdata.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: hasdata-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for hasdata-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: hasdata-com
provider_slug: hasdata-com
slug: hasdata-com-domain-security
source_filename: hasdata-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hasdata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 12:44:15 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: docs.hasdata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 16:06:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.hasdata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 05:03:17 2027 GMT\n  hsts: null\ndomains:\n- domain: hasdata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hasdata-com/security/hasdata-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Web Scraping
- Data Pipeline
- Artificial Intelligence
- Automation
---
