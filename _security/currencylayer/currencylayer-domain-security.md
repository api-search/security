---
api_specs:
- filename: currencylayer-change-api-openapi.yml
  format: yaml
  label: Currencylayer Change API
  slug: currencylayer-change-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencylayer/openapi/currencylayer-change-api-openapi.yml
- filename: currencylayer-conversion-api-openapi.yml
  format: yaml
  label: Currencylayer Conversion API
  slug: currencylayer-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencylayer/openapi/currencylayer-conversion-api-openapi.yml
- filename: currencylayer-rates-api-openapi.yml
  format: yaml
  label: Currencylayer Rates API
  slug: currencylayer-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencylayer/openapi/currencylayer-rates-api-openapi.yml
- filename: currencylayer-symbols-api-openapi.yml
  format: yaml
  label: Currencylayer Symbols API
  slug: currencylayer-symbols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencylayer/openapi/currencylayer-symbols-api-openapi.yml
- filename: currencylayer-time-frame-api-openapi.yml
  format: yaml
  label: Currencylayer Time Frame API
  slug: currencylayer-time-frame-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencylayer/openapi/currencylayer-time-frame-api-openapi.yml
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
  domain: currencylayer.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apilayer.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - facebook
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb  9 05:34:53 2027 GMT
  host: currencylayer.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 28 05:22:29 2027 GMT
  host: api.apilayer.com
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
- cert_expires: Feb  9 05:34:53 2027 GMT
  host: api.currencylayer.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Currencylayer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Currencylayer, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Currencylayer
provider_slug: currencylayer
slug: currencylayer-domain-security
source_filename: currencylayer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: currencylayer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 05:34:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.apilayer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 05:22:29 2027 GMT\n  hsts: null\n- host: api.currencylayer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 05:34:53 2027 GMT\n  hsts: null\ndomains:\n- domain: currencylayer.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: apilayer.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/currencylayer/security/currencylayer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Foreign Exchange
- Conversion
- Historical Rates
- Time Frame
- Change Report
- Precious Metals
- APILayer
- Public APIs
---
