---
api_specs:
- filename: heaven-dev-project-api-openapi.yml
  format: yaml
  label: Heaven Project API
  slug: heaven-dev-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heaven-dev/openapi/heaven-dev-project-api-openapi.yml
- filename: heaven-dev-runs-api-openapi.yml
  format: yaml
  label: Heaven Runs API
  slug: heaven-dev-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heaven-dev/openapi/heaven-dev-runs-api-openapi.yml
- filename: heaven-dev-sandbox-templates-api-openapi.yml
  format: yaml
  label: Heaven Sandbox Templates API
  slug: heaven-dev-sandbox-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heaven-dev/openapi/heaven-dev-sandbox-templates-api-openapi.yml
- filename: heaven-dev-sandboxes-api-openapi.yml
  format: yaml
  label: Heaven Sandboxes API
  slug: heaven-dev-sandboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heaven-dev/openapi/heaven-dev-sandboxes-api-openapi.yml
- filename: heaven-dev-snapshots-api-openapi.yml
  format: yaml
  label: Heaven Snapshots API
  slug: heaven-dev-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heaven-dev/openapi/heaven-dev-snapshots-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: heaven.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 06:03:45 2027 GMT
  host: heaven.dev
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
name: Heaven Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Heaven, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Heaven
provider_slug: heaven-dev
slug: heaven-dev-domain-security
source_filename: heaven-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: heaven.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 06:03:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: heaven.dev\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/heaven-dev/security/heaven-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Sandbox
- Virtual Machines
- AI Agents
- Code Execution
- MCP
- Developer Tools
- CI/CD
- Cloud Infrastructure
---
