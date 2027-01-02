---
api_specs:
- filename: rely-automations-api-openapi.yml
  format: yaml
  label: Rely.io Automations API
  slug: rely-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rely/openapi/rely-automations-api-openapi.yml
- filename: rely-blueprints-api-openapi.yml
  format: yaml
  label: Rely.io Blueprints API
  slug: rely-blueprints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rely/openapi/rely-blueprints-api-openapi.yml
- filename: rely-entities-api-openapi.yml
  format: yaml
  label: Rely.io Entities API
  slug: rely-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rely/openapi/rely-entities-api-openapi.yml
- filename: rely-scorecards-api-openapi.yml
  format: yaml
  label: Rely.io Scorecards API
  slug: rely-scorecards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rely/openapi/rely-scorecards-api-openapi.yml
- filename: rely-self-service-actions-api-openapi.yml
  format: yaml
  label: Rely.io Self-Service Actions API
  slug: rely-self-service-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rely/openapi/rely-self-service-actions-api-openapi.yml
- filename: rely-users-api-openapi.yml
  format: yaml
  label: Rely.io Users API
  slug: rely-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rely/openapi/rely-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazonaws.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: rely.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: www.rely.io
  https: false
  https_record:
    present: false
- cert_expires: Feb 14 15:22:38 2027 GMT
  host: docs.rely.io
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
- host: api.rely.io
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rely.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rely.io, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Rely.io
provider_slug: rely
slug: rely-domain-security
source_filename: rely-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rely.io\n  https_record:\n    present: false\n  https: false\n- host: docs.rely.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 15:22:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.rely.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: rely.io\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rely/security/rely-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Developer Experience
- Internal Developer Portal
- Platform Engineering
- Software Catalog
- Service Catalog
- Engineering Scorecards
- Developer Portal
---
