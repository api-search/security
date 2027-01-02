---
api_specs:
- filename: parsec-app-rule-api-openapi.yml
  format: yaml
  label: Parsec App Rule API
  slug: parsec-app-rule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsec/openapi/parsec-app-rule-api-openapi.yml
- filename: parsec-audit-log-api-openapi.yml
  format: yaml
  label: Parsec Audit Log API
  slug: parsec-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsec/openapi/parsec-audit-log-api-openapi.yml
- filename: parsec-group-api-openapi.yml
  format: yaml
  label: Parsec Group API
  slug: parsec-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsec/openapi/parsec-group-api-openapi.yml
- filename: parsec-guest-access-invite-api-openapi.yml
  format: yaml
  label: Parsec Guest Access Invite API
  slug: parsec-guest-access-invite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsec/openapi/parsec-guest-access-invite-api-openapi.yml
- filename: parsec-machine-api-openapi.yml
  format: yaml
  label: Parsec Machine API
  slug: parsec-machine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsec/openapi/parsec-machine-api-openapi.yml
- filename: parsec-member-api-openapi.yml
  format: yaml
  label: Parsec Member API
  slug: parsec-member-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsec/openapi/parsec-member-api-openapi.yml
- filename: parsec-member-invite-api-openapi.yml
  format: yaml
  label: Parsec Member Invite API
  slug: parsec-member-invite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsec/openapi/parsec-member-invite-api-openapi.yml
- filename: parsec-relay-api-openapi.yml
  format: yaml
  label: Parsec Relay API
  slug: parsec-relay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parsec/openapi/parsec-relay-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: parsec.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - stripe
hosts:
- cert_expires: Feb  9 04:45:39 2027 GMT
  host: www.parsec.app
  hsts: true
  hsts_max_age: 31540000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 04:45:39 2027 GMT
  host: parsec.app
  hsts: true
  hsts_max_age: 31540000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 04:45:39 2027 GMT
  host: api.parsec.app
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
name: Parsec Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Parsec, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Parsec
provider_slug: parsec
slug: parsec-domain-security
source_filename: parsec-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.parsec.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 04:45:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31540000\n- host: parsec.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 04:45:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31540000\n- host: api.parsec.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 04:45:39 2027 GMT\n  hsts: null\ndomains:\n- domain: parsec.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"\
  ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/parsec/security/parsec-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Remote Desktop
- Cloud Gaming
- Streaming
- Virtual Desktop
- Team Management
- Developer Tools
- Gaming
---
