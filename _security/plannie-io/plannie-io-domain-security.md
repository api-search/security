---
api_specs:
- filename: plannie-io-activity-api-openapi.yml
  format: yaml
  label: Plannie Activity API
  slug: plannie-io-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-activity-api-openapi.yml
- filename: plannie-io-check-ins-api-openapi.yml
  format: yaml
  label: Plannie Check Ins API
  slug: plannie-io-check-ins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-check-ins-api-openapi.yml
- filename: plannie-io-chores-api-openapi.yml
  format: yaml
  label: Plannie Chores API
  slug: plannie-io-chores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-chores-api-openapi.yml
- filename: plannie-io-events-api-openapi.yml
  format: yaml
  label: Plannie Events API
  slug: plannie-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-events-api-openapi.yml
- filename: plannie-io-files-api-openapi.yml
  format: yaml
  label: Plannie Files API
  slug: plannie-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-files-api-openapi.yml
- filename: plannie-io-lists-api-openapi.yml
  format: yaml
  label: Plannie Lists API
  slug: plannie-io-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-lists-api-openapi.yml
- filename: plannie-io-meals-api-openapi.yml
  format: yaml
  label: Plannie Meals API
  slug: plannie-io-meals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-meals-api-openapi.yml
- filename: plannie-io-members-api-openapi.yml
  format: yaml
  label: Plannie Members API
  slug: plannie-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-members-api-openapi.yml
- filename: plannie-io-recipes-api-openapi.yml
  format: yaml
  label: Plannie Recipes API
  slug: plannie-io-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-recipes-api-openapi.yml
- filename: plannie-io-tasks-api-openapi.yml
  format: yaml
  label: Plannie Tasks API
  slug: plannie-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plannie-io/openapi/plannie-io-tasks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:kai@looupe.io"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: plannie.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 09:41:16 2027 GMT
  host: plannie.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Plannie Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Plannie, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Plannie
provider_slug: plannie-io
slug: plannie-io-domain-security
source_filename: plannie-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: plannie.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 09:41:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: plannie.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:kai@looupe.io\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plannie-io/security/plannie-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Family Calendar
- Calendar Sync
- Household Organization
- Productivity
- Model Context Protocol
- AI Assistants
---
