---
api_specs:
- filename: perforce-activity-api-openapi.yml
  format: yaml
  label: Perforce Activity API
  slug: perforce-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perforce/openapi/perforce-activity-api-openapi.yml
- filename: perforce-changes-api-openapi.yml
  format: yaml
  label: Perforce Changes API
  slug: perforce-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perforce/openapi/perforce-changes-api-openapi.yml
- filename: perforce-comments-api-openapi.yml
  format: yaml
  label: Perforce Comments API
  slug: perforce-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perforce/openapi/perforce-comments-api-openapi.yml
- filename: perforce-projects-api-openapi.yml
  format: yaml
  label: Perforce Projects API
  slug: perforce-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perforce/openapi/perforce-projects-api-openapi.yml
- filename: perforce-reviews-api-openapi.yml
  format: yaml
  label: Perforce Reviews API
  slug: perforce-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perforce/openapi/perforce-reviews-api-openapi.yml
- filename: perforce-version-api-openapi.yml
  format: yaml
  label: Perforce Version API
  slug: perforce-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perforce/openapi/perforce-version-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@perforce.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: perforce.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Jun  9 23:59:59 2027 GMT
  host: www.perforce.com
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
- cert_expires: May 12 23:59:59 2027 GMT
  host: help.perforce.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.perforce.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Perforce Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Perforce, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Perforce
provider_slug: perforce
slug: perforce-domain-security
source_filename: perforce-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.perforce.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.perforce.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.perforce.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: perforce.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@perforce.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all:\
  \ -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/perforce/security/perforce-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Version Control
- Project Management
- Automation
- DevOps
- REST API
---
