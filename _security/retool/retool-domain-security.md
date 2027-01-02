---
api_specs:
- filename: retool-apps-api-openapi.yml
  format: yaml
  label: Retool Apps API
  slug: retool-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retool/openapi/retool-apps-api-openapi.yml
- filename: retool-folders-api-openapi.yml
  format: yaml
  label: Retool Folders API
  slug: retool-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retool/openapi/retool-folders-api-openapi.yml
- filename: retool-groups-api-openapi.yml
  format: yaml
  label: Retool Groups API
  slug: retool-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retool/openapi/retool-groups-api-openapi.yml
- filename: retool-resources-api-openapi.yml
  format: yaml
  label: Retool Resources API
  slug: retool-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retool/openapi/retool-resources-api-openapi.yml
- filename: retool-users-api-openapi.yml
  format: yaml
  label: Retool Users API
  slug: retool-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/retool/openapi/retool-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: retool.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - hubspot
  - microsoft
  - miro
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Feb  1 04:39:18 2027 GMT
  host: retool.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 18:35:13 2027 GMT
  host: docs.retool.com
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
- cert_expires: Mar 13 21:19:27 2027 GMT
  host: api.retool.com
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
name: Retool Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Retool, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Retool
provider_slug: retool
slug: retool-domain-security
source_filename: retool-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: retool.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 04:39:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.retool.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 18:35:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.retool.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 21:19:27 2027 GMT\n  hsts: null\ndomains:\n- domain: retool.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\
  \n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - miro\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/retool/security/retool-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Admin Panel
- Dashboards
- Internal Tools
- Low-Code
- No-Code
---
