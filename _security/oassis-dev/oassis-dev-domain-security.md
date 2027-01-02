---
api_specs:
- filename: oassis-dev-account-api-openapi.yml
  format: yaml
  label: Oassis Account API
  slug: oassis-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oassis-dev/openapi/oassis-dev-account-api-openapi.yml
- filename: oassis-dev-agents-api-openapi.yml
  format: yaml
  label: Oassis Agents API
  slug: oassis-dev-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oassis-dev/openapi/oassis-dev-agents-api-openapi.yml
- filename: oassis-dev-discovery-api-openapi.yml
  format: yaml
  label: Oassis Discovery API
  slug: oassis-dev-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oassis-dev/openapi/oassis-dev-discovery-api-openapi.yml
- filename: oassis-dev-web-tasks-api-openapi.yml
  format: yaml
  label: Oassis Web Tasks API
  slug: oassis-dev-web-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oassis-dev/openapi/oassis-dev-web-tasks-api-openapi.yml
- filename: oassis-dev-web-tools-api-openapi.yml
  format: yaml
  label: Oassis Web Tools API
  slug: oassis-dev-web-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oassis-dev/openapi/oassis-dev-web-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: oassis.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 20:44:58 2027 GMT
  host: oassis.dev
  hsts: false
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
- cert_expires: Feb 23 22:10:36 2027 GMT
  host: api.oassis.dev
  hsts: false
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Oassis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Oassis, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Oassis
provider_slug: oassis-dev
slug: oassis-dev-domain-security
source_filename: oassis-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: oassis.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 20:44:58 2027 GMT\n  hsts: false\n- host: api.oassis.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 22:10:36 2027 GMT\n  hsts: false\ndomains:\n- domain: oassis.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/oassis-dev/security/oassis-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Web Scraping
- Browser Automation
- AI Agents
- MCP
---
