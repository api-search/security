---
api_specs:
- filename: sleeper-drafts-api-openapi.yml
  format: yaml
  label: Sleeper Drafts API
  slug: sleeper-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleeper/openapi/sleeper-drafts-api-openapi.yml
- filename: sleeper-leagues-api-openapi.yml
  format: yaml
  label: Sleeper Leagues API
  slug: sleeper-leagues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleeper/openapi/sleeper-leagues-api-openapi.yml
- filename: sleeper-matchups-api-openapi.yml
  format: yaml
  label: Sleeper Matchups API
  slug: sleeper-matchups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleeper/openapi/sleeper-matchups-api-openapi.yml
- filename: sleeper-players-api-openapi.yml
  format: yaml
  label: Sleeper Players API
  slug: sleeper-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleeper/openapi/sleeper-players-api-openapi.yml
- filename: sleeper-playoffs-api-openapi.yml
  format: yaml
  label: Sleeper Playoffs API
  slug: sleeper-playoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleeper/openapi/sleeper-playoffs-api-openapi.yml
- filename: sleeper-state-api-openapi.yml
  format: yaml
  label: Sleeper State API
  slug: sleeper-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleeper/openapi/sleeper-state-api-openapi.yml
- filename: sleeper-transactions-api-openapi.yml
  format: yaml
  label: Sleeper Transactions API
  slug: sleeper-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleeper/openapi/sleeper-transactions-api-openapi.yml
- filename: sleeper-users-api-openapi.yml
  format: yaml
  label: Sleeper Users API
  slug: sleeper-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleeper/openapi/sleeper-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sleeper.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sleeper.app
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 15 08:23:45 2027 GMT
  host: www.sleeper.com
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 15 08:23:45 2027 GMT
  host: docs.sleeper.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 17 23:11:50 2027 GMT
  host: api.sleeper.app
  hsts: true
  hsts_max_age: 15724800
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
name: Sleeper Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sleeper, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sleeper
provider_slug: sleeper
slug: sleeper-domain-security
source_filename: sleeper-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sleeper.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 08:23:45 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\n- host: docs.sleeper.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 08:23:45 2027 GMT\n  hsts: false\n- host: api.sleeper.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 23:11:50 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\ndomains:\n- domain: sleeper.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n\
  \  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: sleeper.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sleeper/security/sleeper-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fantasy Sports
- Sports
- Fantasy Football
- Gaming
- Sports Data
- League
- Consumer
---
