---
api_specs:
- filename: plane-so-cycle-work-items-api-openapi.yml
  format: yaml
  label: Plane Cycle Work Items API
  slug: plane-so-cycle-work-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plane-so/openapi/plane-so-cycle-work-items-api-openapi.yml
- filename: plane-so-cycles-api-openapi.yml
  format: yaml
  label: Plane Cycles API
  slug: plane-so-cycles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plane-so/openapi/plane-so-cycles-api-openapi.yml
- filename: plane-so-labels-api-openapi.yml
  format: yaml
  label: Plane Labels API
  slug: plane-so-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plane-so/openapi/plane-so-labels-api-openapi.yml
- filename: plane-so-members-api-openapi.yml
  format: yaml
  label: Plane Members API
  slug: plane-so-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plane-so/openapi/plane-so-members-api-openapi.yml
- filename: plane-so-module-work-items-api-openapi.yml
  format: yaml
  label: Plane Module Work Items API
  slug: plane-so-module-work-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plane-so/openapi/plane-so-module-work-items-api-openapi.yml
- filename: plane-so-modules-api-openapi.yml
  format: yaml
  label: Plane Modules API
  slug: plane-so-modules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plane-so/openapi/plane-so-modules-api-openapi.yml
- filename: plane-so-projects-api-openapi.yml
  format: yaml
  label: Plane Projects API
  slug: plane-so-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plane-so/openapi/plane-so-projects-api-openapi.yml
- filename: plane-so-states-api-openapi.yml
  format: yaml
  label: Plane States API
  slug: plane-so-states-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plane-so/openapi/plane-so-states-api-openapi.yml
- filename: plane-so-work-item-comments-api-openapi.yml
  format: yaml
  label: Plane Work Item Comments API
  slug: plane-so-work-item-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plane-so/openapi/plane-so-work-item-comments-api-openapi.yml
- filename: plane-so-work-item-links-api-openapi.yml
  format: yaml
  label: Plane Work Item Links API
  slug: plane-so-work-item-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plane-so/openapi/plane-so-work-item-links-api-openapi.yml
- filename: plane-so-work-items-api-openapi.yml
  format: yaml
  label: Plane Work Items API
  slug: plane-so-work-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plane-so/openapi/plane-so-work-items-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:legal@plane.so"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: plane.so
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - google
  - notion
  - slack
hosts:
- cert_expires: Feb 10 07:04:32 2027 GMT
  host: plane.so
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 11:14:29 2027 GMT
  host: developers.plane.so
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
- cert_expires: Feb  2 10:32:18 2027 GMT
  host: api.plane.so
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Plane Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Plane, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Plane
provider_slug: plane-so
slug: plane-so-domain-security
source_filename: plane-so-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: plane.so\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 07:04:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.plane.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 11:14:29 2027 GMT\n  hsts: false\n- host: api.plane.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 10:32:18 2027 GMT\n  hsts: false\ndomains:\n- domain: plane.so\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild\
  \ \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:legal@plane.so\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - notion\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plane-so/security/plane-so-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Project Management
- Issue Tracking
- Work Management
- Open Source
- Productivity
---
