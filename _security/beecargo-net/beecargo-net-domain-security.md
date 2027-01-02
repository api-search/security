---
api_specs:
- filename: beecargo-net-agent-api-openapi.yml
  format: yaml
  label: Beecargo Agent API
  slug: beecargo-net-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beecargo-net/openapi/beecargo-net-agent-api-openapi.yml
- filename: beecargo-net-connect-api-openapi.yml
  format: yaml
  label: Beecargo Connect API
  slug: beecargo-net-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beecargo-net/openapi/beecargo-net-connect-api-openapi.yml
- filename: beecargo-net-downloads-api-openapi.yml
  format: yaml
  label: Beecargo Downloads API
  slug: beecargo-net-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beecargo-net/openapi/beecargo-net-downloads-api-openapi.yml
- filename: beecargo-net-files-api-openapi.yml
  format: yaml
  label: Beecargo Files API
  slug: beecargo-net-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beecargo-net/openapi/beecargo-net-files-api-openapi.yml
- filename: beecargo-net-folders-api-openapi.yml
  format: yaml
  label: Beecargo Folders API
  slug: beecargo-net-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beecargo-net/openapi/beecargo-net-folders-api-openapi.yml
- filename: beecargo-net-system-api-openapi.yml
  format: yaml
  label: Beecargo System API
  slug: beecargo-net-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beecargo-net/openapi/beecargo-net-system-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: beecargo.net
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: beecargo.net
  https: false
  https_record:
    present: false
- host: api.beecargo.net
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Beecargo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Beecargo, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Beecargo
provider_slug: beecargo-net
slug: beecargo-net-domain-security
source_filename: beecargo-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: beecargo.net\n  https_record:\n    present: false\n  https: false\n- host: api.beecargo.net\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: beecargo.net\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/beecargo-net/security/beecargo-net-domain-security.yml
summary_line: DMARC
tags:
- File Hosting
- Share Links
- Developers
- Agents
---
