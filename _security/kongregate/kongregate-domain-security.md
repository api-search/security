---
api_specs:
- filename: kongregate-authenticate-json-api-openapi.yml
  format: yaml
  label: Kongregate Authenticate.json API
  slug: kongregate-authenticate-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kongregate/openapi/kongregate-authenticate-json-api-openapi.yml
- filename: kongregate-characters-json-api-openapi.yml
  format: yaml
  label: Kongregate Characters.json API
  slug: kongregate-characters-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kongregate/openapi/kongregate-characters-json-api-openapi.yml
- filename: kongregate-guilds-api-openapi.yml
  format: yaml
  label: Kongregate Guilds API
  slug: kongregate-guilds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kongregate/openapi/kongregate-guilds-api-openapi.yml
- filename: kongregate-guilds-json-api-openapi.yml
  format: yaml
  label: Kongregate Guilds.json API
  slug: kongregate-guilds-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kongregate/openapi/kongregate-guilds-json-api-openapi.yml
- filename: kongregate-high-scores-api-openapi.yml
  format: yaml
  label: Kongregate High Scores API
  slug: kongregate-high-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kongregate/openapi/kongregate-high-scores-api-openapi.yml
- filename: kongregate-items-json-api-openapi.yml
  format: yaml
  label: Kongregate Items.json API
  slug: kongregate-items-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kongregate/openapi/kongregate-items-json-api-openapi.yml
- filename: kongregate-kongpanions-api-openapi.yml
  format: yaml
  label: Kongregate Kongpanions API
  slug: kongregate-kongpanions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kongregate/openapi/kongregate-kongpanions-api-openapi.yml
- filename: kongregate-kongpanions-json-api-openapi.yml
  format: yaml
  label: Kongregate Kongpanions.json API
  slug: kongregate-kongpanions-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kongregate/openapi/kongregate-kongpanions-json-api-openapi.yml
- filename: kongregate-shared-links-api-openapi.yml
  format: yaml
  label: Kongregate Shared Links API
  slug: kongregate-shared-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kongregate/openapi/kongregate-shared-links-api-openapi.yml
- filename: kongregate-submit-statistics-json-api-openapi.yml
  format: yaml
  label: Kongregate Submit Statistics.json API
  slug: kongregate-submit-statistics-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kongregate/openapi/kongregate-submit-statistics-json-api-openapi.yml
- filename: kongregate-use-item-json-api-openapi.yml
  format: yaml
  label: Kongregate Use Item.json API
  slug: kongregate-use-item-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kongregate/openapi/kongregate-use-item-json-api-openapi.yml
- filename: kongregate-user-info-json-api-openapi.yml
  format: yaml
  label: Kongregate User Info.json API
  slug: kongregate-user-info-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kongregate/openapi/kongregate-user-info-json-api-openapi.yml
- filename: kongregate-user-items-json-api-openapi.yml
  format: yaml
  label: Kongregate User Items.json API
  slug: kongregate-user-items-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kongregate/openapi/kongregate-user-items-json-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "comodoca.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: kongregate.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - globalsign
  - google
hosts:
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: www.kongregate.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 17:32:49 2027 GMT
  host: docs.kongregate.com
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
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: cdn1.kongregate.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kongregate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kongregate, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Kongregate
provider_slug: kongregate
slug: kongregate-domain-security
source_filename: kongregate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kongregate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: false\n- host: docs.kongregate.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 17:32:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: cdn1.kongregate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: kongregate.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n\
  \  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - globalsign\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kongregate/security/kongregate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Gaming
- Games
- Game Development
- Browser Games
- Virtual Goods
- Microtransactions
- Leaderboards
- Player Identity
- Unity
- Developer Platform
---
