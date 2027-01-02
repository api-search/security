---
api_specs:
- filename: refersion-affiliates-api-openapi.yml
  format: yaml
  label: Refersion Affiliates API
  slug: refersion-affiliates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refersion/openapi/refersion-affiliates-api-openapi.yml
- filename: refersion-conversions-api-openapi.yml
  format: yaml
  label: Refersion Conversions API
  slug: refersion-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refersion/openapi/refersion-conversions-api-openapi.yml
- filename: refersion-offers-api-openapi.yml
  format: yaml
  label: Refersion Offers API
  slug: refersion-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refersion/openapi/refersion-offers-api-openapi.yml
- filename: refersion-reporting-api-openapi.yml
  format: yaml
  label: Refersion Reporting API
  slug: refersion-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refersion/openapi/refersion-reporting-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: refersion.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: refersion.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 23:15:13 2027 GMT
  host: www.refersion.com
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
- cert_expires: Feb 17 03:16:40 2027 GMT
  host: www.refersion.dev
  hsts: false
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
- cert_expires: Feb 15 16:02:29 2027 GMT
  host: api.refersion.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Refersion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Refersion, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Refersion
provider_slug: refersion
slug: refersion-domain-security
source_filename: refersion-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.refersion.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 23:15:13 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: www.refersion.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 03:16:40 2027 GMT\n  hsts: false\n- host: api.refersion.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 16:02:29 2027 GMT\n  hsts: null\ndomains:\n- domain: refersion.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - apple\n\
  \  - atlassian\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: refersion.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/refersion/security/refersion-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Affiliate Marketing
- Influencer Marketing
- E-Commerce
- Referral Tracking
- Commission Management
- Shopify
---
