---
api_specs:
- filename: envato-market-api-openapi.yml
  format: yaml
  label: Envato Market API
  slug: envato-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envato/openapi/envato-market-api-openapi.yml
- filename: envato-search-api-openapi.yml
  format: yaml
  label: Envato Search API
  slug: envato-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envato/openapi/envato-search-api-openapi.yml
- filename: envato-author-api-openapi.yml
  format: yaml
  label: Envato Author API
  slug: envato-author-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envato/openapi/envato-author-api-openapi.yml
- filename: envato-catalog-api-openapi.yml
  format: yaml
  label: Envato Catalog API
  slug: envato-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envato/openapi/envato-catalog-api-openapi.yml
- filename: envato-downloads-api-openapi.yml
  format: yaml
  label: Envato Downloads API
  slug: envato-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envato/openapi/envato-downloads-api-openapi.yml
- filename: envato-items-api-openapi.yml
  format: yaml
  label: Envato Items API
  slug: envato-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envato/openapi/envato-items-api-openapi.yml
- filename: envato-user-api-openapi.yml
  format: yaml
  label: Envato User API
  slug: envato-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envato/openapi/envato-user-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: envato.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - facebook
  - google
  - miro
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Feb 17 08:27:57 2027 GMT
  host: envato.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  3 23:39:09 2027 GMT
  host: help.elements.envato.com
  hsts: true
  hsts_max_age: 259200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 21:23:39 2027 GMT
  host: elements.envato.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Envato Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Envato, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Envato
provider_slug: envato
slug: envato-domain-security
source_filename: envato-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: envato.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 08:27:57 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: help.elements.envato.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:39:09 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\n- host: elements.envato.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 21:23:39 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: envato.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - facebook\n  - google\n  - miro\n  - openai\n\
  \  - slack\n  - stripe\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/envato/security/envato-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Stock Media
- Marketplace
- Themes
- Audio
- Video
- Graphics
- Subscription
- Australia
---
