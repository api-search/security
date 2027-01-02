---
api_specs:
- filename: gumgum-image-api-openapi.yml
  format: yaml
  label: GumGum Image API
  slug: gumgum-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gumgum/openapi/gumgum-image-api-openapi.yml
- filename: gumgum-intravideo-api-openapi.yml
  format: yaml
  label: GumGum Intravideo API
  slug: gumgum-intravideo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gumgum/openapi/gumgum-intravideo-api-openapi.yml
- filename: gumgum-page-api-openapi.yml
  format: yaml
  label: GumGum Page API
  slug: gumgum-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gumgum/openapi/gumgum-page-api-openapi.yml
- filename: gumgum-text-api-openapi.yml
  format: yaml
  label: GumGum Text API
  slug: gumgum-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gumgum/openapi/gumgum-text-api-openapi.yml
- filename: gumgum-video-api-openapi.yml
  format: yaml
  label: GumGum Video API
  slug: gumgum-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gumgum/openapi/gumgum-video-api-openapi.yml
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
  domain: gumgum.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - dropbox
  - google
  - microsoft
  - miro
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: prebid.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: gumgum.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 21:28:19 2027 GMT
  host: docs.prebid.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jul  3 05:54:08 2027 GMT
  host: g2.gumgum.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: GumGum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GumGum, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: GumGum
provider_slug: gumgum
slug: gumgum-domain-security
source_filename: gumgum-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gumgum.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.prebid.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 21:28:19 2027 GMT\n  hsts: false\n- host: g2.gumgum.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  3 05:54:08 2027 GMT\n  hsts: false\ndomains:\n- domain: gumgum.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - dropbox\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: prebid.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gumgum/security/gumgum-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Advertising
- AdTech
- Contextual Advertising
- Brand Safety
- Content Classification
- Computer Vision
- Natural Language Processing
- Video Analysis
- Image Analysis
- Connected TV
- Header Bidding
- Programmatic Advertising
- Iab Taxonomy
- Content Moderation
---
