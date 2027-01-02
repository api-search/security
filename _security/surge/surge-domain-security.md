---
api_specs:
- filename: surge-accounts-api-openapi.yml
  format: yaml
  label: Surge Accounts API
  slug: surge-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-accounts-api-openapi.yml
- filename: surge-audiences-api-openapi.yml
  format: yaml
  label: Surge Audiences API
  slug: surge-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-audiences-api-openapi.yml
- filename: surge-blasts-api-openapi.yml
  format: yaml
  label: Surge Blasts API
  slug: surge-blasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-blasts-api-openapi.yml
- filename: surge-blocked-contacts-api-openapi.yml
  format: yaml
  label: Surge Blocked contacts API
  slug: surge-blocked-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-blocked-contacts-api-openapi.yml
- filename: surge-campaigns-api-openapi.yml
  format: yaml
  label: Surge Campaigns API
  slug: surge-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-campaigns-api-openapi.yml
- filename: surge-contacts-api-openapi.yml
  format: yaml
  label: Surge Contacts API
  slug: surge-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-contacts-api-openapi.yml
- filename: surge-messages-api-openapi.yml
  format: yaml
  label: Surge Messages API
  slug: surge-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-messages-api-openapi.yml
- filename: surge-phone-numbers-api-openapi.yml
  format: yaml
  label: Surge Phone numbers API
  slug: surge-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-phone-numbers-api-openapi.yml
- filename: surge-recordings-api-openapi.yml
  format: yaml
  label: Surge Recordings API
  slug: surge-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-recordings-api-openapi.yml
- filename: surge-tokens-api-openapi.yml
  format: yaml
  label: Surge Tokens API
  slug: surge-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-tokens-api-openapi.yml
- filename: surge-toll-free-campaigns-api-openapi.yml
  format: yaml
  label: Surge Toll-Free Campaigns API
  slug: surge-toll-free-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-toll-free-campaigns-api-openapi.yml
- filename: surge-users-api-openapi.yml
  format: yaml
  label: Surge Users API
  slug: surge-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-users-api-openapi.yml
- filename: surge-verifications-api-openapi.yml
  format: yaml
  label: Surge Verifications API
  slug: surge-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-verifications-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: surge.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - slack
hosts:
- cert_expires: Mar  4 18:35:36 2027 GMT
  host: surge.app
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Surge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Surge, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Surge
provider_slug: surge
slug: surge-domain-security
source_filename: surge-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: surge.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 18:35:36 2027 GMT\n  hsts: false\ndomains:\n- domain: surge.app\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/surge/security/surge-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- SMS
- Messaging
- MMS
- Voice
- Telecommunications
- 10DLC
- Phone Verification
- MCP
---
