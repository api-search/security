---
api_specs:
- filename: giphy-analytics-api-openapi.yml
  format: yaml
  label: Giphy Analytics API
  slug: giphy-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giphy/openapi/giphy-analytics-api-openapi.yml
- filename: giphy-animate-api-openapi.yml
  format: yaml
  label: Giphy Animate API
  slug: giphy-animate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giphy/openapi/giphy-animate-api-openapi.yml
- filename: giphy-categories-api-openapi.yml
  format: yaml
  label: Giphy Categories API
  slug: giphy-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giphy/openapi/giphy-categories-api-openapi.yml
- filename: giphy-channels-api-openapi.yml
  format: yaml
  label: Giphy Channels API
  slug: giphy-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giphy/openapi/giphy-channels-api-openapi.yml
- filename: giphy-clips-api-openapi.yml
  format: yaml
  label: Giphy Clips API
  slug: giphy-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giphy/openapi/giphy-clips-api-openapi.yml
- filename: giphy-emoji-api-openapi.yml
  format: yaml
  label: Giphy Emoji API
  slug: giphy-emoji-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giphy/openapi/giphy-emoji-api-openapi.yml
- filename: giphy-gifs-api-openapi.yml
  format: yaml
  label: Giphy GIFs API
  slug: giphy-gifs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giphy/openapi/giphy-gifs-api-openapi.yml
- filename: giphy-search-discovery-api-openapi.yml
  format: yaml
  label: Giphy Search Discovery API
  slug: giphy-search-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giphy/openapi/giphy-search-discovery-api-openapi.yml
- filename: giphy-stickers-api-openapi.yml
  format: yaml
  label: Giphy Stickers API
  slug: giphy-stickers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giphy/openapi/giphy-stickers-api-openapi.yml
- filename: giphy-upload-api-openapi.yml
  format: yaml
  label: Giphy Upload API
  slug: giphy-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giphy/openapi/giphy-upload-api-openapi.yml
- filename: giphy-utilities-api-openapi.yml
  format: yaml
  label: Giphy Utilities API
  slug: giphy-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/giphy/openapi/giphy-utilities-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: giphy.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - openai
hosts:
- cert_expires: Apr 13 21:05:20 2027 GMT
  host: giphy.com
  hsts: true
  hsts_max_age: 15465600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 13 21:05:20 2027 GMT
  host: developers.giphy.com
  hsts: true
  hsts_max_age: 15465600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 13 21:05:20 2027 GMT
  host: api.giphy.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Giphy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Giphy, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Giphy
provider_slug: giphy
slug: giphy-domain-security
source_filename: giphy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: giphy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 13 21:05:20 2027 GMT\n  hsts: true\n  hsts_max_age: 15465600\n- host: developers.giphy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 13 21:05:20 2027 GMT\n  hsts: true\n  hsts_max_age: 15465600\n- host: api.giphy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 13 21:05:20 2027 GMT\n  hsts: null\ndomains:\n- domain: giphy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - openai\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/giphy/security/giphy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Photography
- Media
- GIFs
- Stickers
- Emoji
- Video
- Messaging
- Social
- Meta
---
