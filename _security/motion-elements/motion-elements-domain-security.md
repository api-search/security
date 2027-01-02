---
api_specs:
- filename: motion-elements-account-api-openapi.yml
  format: yaml
  label: Motion Elements Account API
  slug: motion-elements-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/motion-elements/openapi/motion-elements-account-api-openapi.yml
- filename: motion-elements-elements-api-openapi.yml
  format: yaml
  label: Motion Elements API
  slug: motion-elements-elements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/motion-elements/openapi/motion-elements-elements-api-openapi.yml
- filename: motion-elements-media-types-api-openapi.yml
  format: yaml
  label: Motion Elements Media types API
  slug: motion-elements-media-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/motion-elements/openapi/motion-elements-media-types-api-openapi.yml
- filename: motion-elements-search-api-openapi.yml
  format: yaml
  label: Motion Elements Search API
  slug: motion-elements-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/motion-elements/openapi/motion-elements-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: motionelements.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - postman
  - stripe
hosts:
- cert_expires: Feb 11 06:59:45 2027 GMT
  host: motionelements.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 16 08:57:45 2027 GMT
  host: www.motionelements.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 16 08:57:45 2027 GMT
  host: api.motionelements.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Motion Elements Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Motion Elements, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Motion Elements
provider_slug: motion-elements
slug: motion-elements-domain-security
source_filename: motion-elements-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: motionelements.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 06:59:45 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: www.motionelements.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 08:57:45 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: api.motionelements.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 08:57:45 2027 GMT\n  hsts: null\ndomains:\n- domain: motionelements.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  - microsoft\n  - postman\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/motion-elements/security/motion-elements-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Media
- Stock Media
- Video
- Music
- Sound Effects
- Templates
- Marketplace
- Creative Assets
- Generative AI
- Search
- Company
---
