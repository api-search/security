---
api_specs:
- filename: blazepizza-blazepizza-api-api-openapi.yml
  format: yaml
  label: Blazepizza Blazepizza API
  slug: blazepizza-blazepizza-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blazepizza/openapi/blazepizza-blazepizza-api-api-openapi.yml
- filename: blazepizza-cat-pic-api-openapi.yml
  format: yaml
  label: Blazepizza Cat Pic API
  slug: blazepizza-cat-pic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blazepizza/openapi/blazepizza-cat-pic-api-openapi.yml
- filename: blazepizza-foo-api-openapi.yml
  format: yaml
  label: Blazepizza Foo API
  slug: blazepizza-foo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blazepizza/openapi/blazepizza-foo-api-openapi.yml
- filename: blazepizza-http-api-openapi.yml
  format: yaml
  label: Blazepizza HTTP API
  slug: blazepizza-http-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blazepizza/openapi/blazepizza-http-api-openapi.yml
- filename: blazepizza-image-api-openapi.yml
  format: yaml
  label: Blazepizza Image API
  slug: blazepizza-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blazepizza/openapi/blazepizza-image-api-openapi.yml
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
  domain: blazepizza.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
- bimi: true
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:tls-abuse@cloudflare.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: cloudflare.com
  mta_sts: true
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - miro
  - openai
  - stripe
hosts:
- cert_expires: Mar 10 08:43:49 2027 GMT
  host: www.blazepizza.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  8 20:58:33 2027 GMT
  host: developers.cloudflare.com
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
- host: your-worker.dev
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Blazepizza Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blazepizza, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Blazepizza
provider_slug: blazepizza
slug: blazepizza-domain-security
source_filename: blazepizza-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.blazepizza.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 08:43:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.cloudflare.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 20:58:33 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: your-worker.dev\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: blazepizza.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cloudflare.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:tls-abuse@cloudflare.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  mx: 4\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blazepizza/security/blazepizza-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fast Casual
- Pizza
- Restaurant
- Franchise
---
