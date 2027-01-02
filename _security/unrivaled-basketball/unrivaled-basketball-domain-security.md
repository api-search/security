---
api_specs:
- filename: unrivaled-basketball-games-api-openapi.yml
  format: yaml
  label: Unrivaled Basketball Games API
  slug: unrivaled-basketball-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unrivaled-basketball/openapi/unrivaled-basketball-games-api-openapi.yml
- filename: unrivaled-basketball-league-api-openapi.yml
  format: yaml
  label: Unrivaled Basketball League API
  slug: unrivaled-basketball-league-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unrivaled-basketball/openapi/unrivaled-basketball-league-api-openapi.yml
- filename: unrivaled-basketball-players-api-openapi.yml
  format: yaml
  label: Unrivaled Basketball Players API
  slug: unrivaled-basketball-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unrivaled-basketball/openapi/unrivaled-basketball-players-api-openapi.yml
- filename: unrivaled-basketball-seasons-api-openapi.yml
  format: yaml
  label: Unrivaled Basketball Seasons API
  slug: unrivaled-basketball-seasons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unrivaled-basketball/openapi/unrivaled-basketball-seasons-api-openapi.yml
- filename: unrivaled-basketball-series-api-openapi.yml
  format: yaml
  label: Unrivaled Basketball Series API
  slug: unrivaled-basketball-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unrivaled-basketball/openapi/unrivaled-basketball-series-api-openapi.yml
- filename: unrivaled-basketball-teams-api-openapi.yml
  format: yaml
  label: Unrivaled Basketball Teams API
  slug: unrivaled-basketball-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unrivaled-basketball/openapi/unrivaled-basketball-teams-api-openapi.yml
- filename: unrivaled-basketball-tournaments-api-openapi.yml
  format: yaml
  label: Unrivaled Basketball Tournaments API
  slug: unrivaled-basketball-tournaments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unrivaled-basketball/openapi/unrivaled-basketball-tournaments-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "amazontrust.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: unrivaled.basketball
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sportradar.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - postman
hosts:
- cert_expires: Mar 12 03:14:34 2027 GMT
  host: www.unrivaled.basketball
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 06:07:24 2027 GMT
  host: developer.sportradar.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jun 25 08:39:24 2027 GMT
  host: api.sportradar.com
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
name: Unrivaled Basketball Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unrivaled Basketball, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Unrivaled Basketball
provider_slug: unrivaled-basketball
slug: unrivaled-basketball-domain-security
source_filename: unrivaled-basketball-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.unrivaled.basketball\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 03:14:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.sportradar.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 06:07:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sportradar.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 25 08:39:24 2027 GMT\n  hsts: null\ndomains:\n- domain: unrivaled.basketball\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0\
  \ issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: sportradar.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unrivaled-basketball/security/unrivaled-basketball-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Consumer
- Basketball
- Sports
- Women's Sports
- Sports Data
- Media
- League
---
