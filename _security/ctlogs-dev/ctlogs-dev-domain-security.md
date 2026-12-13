---
api_specs:
- filename: ctlogs-dev-api-openapi.json
  format: json
  label: ctlogs.dev API API
  slug: ctlogs-dev-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctlogs-dev/openapi/_original/ctlogs-dev-api-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: ctlogs.dev
  spf: true
hosts:
- cert_expires: Jan 27 12:31:43 2027 GMT
  host: ctlogs.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: APPS34 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for APPS34, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: APPS34
provider_slug: ctlogs-dev
slug: ctlogs-dev-domain-security
source_filename: ctlogs-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ctlogs.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 12:31:43 2027 GMT\n  hsts: false\ndomains:\n- domain: ctlogs.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ctlogs-dev/security/ctlogs-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Certificate Transparency
- Search Engines
- JSON
- Open Data
---
