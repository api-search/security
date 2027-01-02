---
api_specs:
- filename: lucra-sports-health-api-openapi.yml
  format: yaml
  label: Lucra Sports Health API
  slug: lucra-sports-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucra-sports/openapi/lucra-sports-health-api-openapi.yml
- filename: lucra-sports-locations-api-openapi.yml
  format: yaml
  label: Lucra Sports Locations API
  slug: lucra-sports-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucra-sports/openapi/lucra-sports-locations-api-openapi.yml
- filename: lucra-sports-recreational-games-api-openapi.yml
  format: yaml
  label: Lucra Sports Recreational Games API
  slug: lucra-sports-recreational-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucra-sports/openapi/lucra-sports-recreational-games-api-openapi.yml
- filename: lucra-sports-states-api-openapi.yml
  format: yaml
  label: Lucra Sports States API
  slug: lucra-sports-states-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucra-sports/openapi/lucra-sports-states-api-openapi.yml
- filename: lucra-sports-tenanttaggroups-api-openapi.yml
  format: yaml
  label: Lucra Sports Tenant Tag Groups API
  slug: lucra-sports-tenanttaggroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucra-sports/openapi/lucra-sports-tenanttaggroups-api-openapi.yml
- filename: lucra-sports-tournaments-api-openapi.yml
  format: yaml
  label: Lucra Sports Tournaments API
  slug: lucra-sports-tournaments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucra-sports/openapi/lucra-sports-tournaments-api-openapi.yml
- filename: lucra-sports-tournaments-legacy-api-openapi.yml
  format: yaml
  label: Lucra Sports Tournaments (Legacy) API
  slug: lucra-sports-tournaments-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucra-sports/openapi/lucra-sports-tournaments-legacy-api-openapi.yml
- filename: lucra-sports-user-score-api-openapi.yml
  format: yaml
  label: Lucra Sports User Score API
  slug: lucra-sports-user-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucra-sports/openapi/lucra-sports-user-score-api-openapi.yml
- filename: lucra-sports-webhooks-api-openapi.yml
  format: yaml
  label: Lucra Sports Webhooks API
  slug: lucra-sports-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucra-sports/openapi/lucra-sports-webhooks-api-openapi.yml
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
  domain: playlucra.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lucrasports.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 09:41:58 2027 GMT
  host: www.playlucra.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 04:28:22 2027 GMT
  host: docs.lucrasports.com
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
- cert_expires: Feb  5 23:59:59 2027 GMT
  host: forge.lucrasports.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lucra Sports Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lucra Sports, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Lucra Sports
provider_slug: lucra-sports
slug: lucra-sports-domain-security
source_filename: lucra-sports-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.playlucra.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 09:41:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.lucrasports.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 04:28:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: forge.lucrasports.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: playlucra.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: lucrasports.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lucra-sports/security/lucra-sports-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Gaming
- Sports
- Gamification
- Loyalty
- Tournaments
- Contests
- Payments
- Wagering
- Embedded Finance
- SDK
- Webhook
- Compliance
---
