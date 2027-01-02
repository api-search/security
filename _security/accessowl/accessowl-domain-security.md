---
api_specs:
- filename: accessowl-access-requests-api-openapi.yml
  format: yaml
  label: AccessOwl Access Requests API
  slug: accessowl-access-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accessowl/openapi/accessowl-access-requests-api-openapi.yml
- filename: accessowl-access-revocations-api-openapi.yml
  format: yaml
  label: AccessOwl Access Revocations API
  slug: accessowl-access-revocations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accessowl/openapi/accessowl-access-revocations-api-openapi.yml
- filename: accessowl-access-states-api-openapi.yml
  format: yaml
  label: AccessOwl Access States API
  slug: accessowl-access-states-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accessowl/openapi/accessowl-access-states-api-openapi.yml
- filename: accessowl-applications-api-openapi.yml
  format: yaml
  label: AccessOwl Applications API
  slug: accessowl-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accessowl/openapi/accessowl-applications-api-openapi.yml
- filename: accessowl-policies-api-openapi.yml
  format: yaml
  label: AccessOwl Policies API
  slug: accessowl-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accessowl/openapi/accessowl-policies-api-openapi.yml
- filename: accessowl-users-api-openapi.yml
  format: yaml
  label: AccessOwl Users API
  slug: accessowl-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accessowl/openapi/accessowl-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: accessowl.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
- bimi: true
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: accessowl.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - zoom
hosts:
- cert_expires: Feb  9 08:59:37 2027 GMT
  host: www.accessowl.io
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
- cert_expires: Jan 30 16:53:49 2027 GMT
  host: docs.accessowl.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb  3 23:46:44 2027 GMT
  host: app.accessowl.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AccessOwl Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AccessOwl, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AccessOwl
provider_slug: accessowl
slug: accessowl-domain-security
source_filename: accessowl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.accessowl.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 08:59:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.accessowl.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 16:53:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.accessowl.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:46:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: accessowl.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0\
  \ issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: accessowl.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - zoom\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/accessowl/security/accessowl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Access Governance
- SaaS Management
- Automation
- Shadow IT
---
