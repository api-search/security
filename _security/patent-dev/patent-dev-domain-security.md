---
api_specs:
- filename: patent-dev-tools-api-openapi.yml
  format: yaml
  label: Patent Connector Tools API
  slug: patent-dev-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/patent-dev/openapi/patent-dev-tools-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dnssec: false
  domain: patent.dev
  spf: true
hosts:
- cert_expires: Jan 29 12:51:32 2027 GMT
  host: patent.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Patent Connector Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Patent Connector, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Patent Connector
provider_slug: patent-dev
slug: patent-dev-domain-security
source_filename: patent-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: patent.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 12:51:32 2027 GMT\n  hsts: false\ndomains:\n- domain: patent.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n"
source_yaml_url: https://artifacts.apis.io/patent-dev/security/patent-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Patents
- Trademarks
- Design
- CLI
---
