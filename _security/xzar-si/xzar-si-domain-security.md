---
api_specs:
- filename: xzar-si-account-api-openapi.yml
  format: yaml
  label: Xzar Network Account API
  slug: xzar-si-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xzar-si/openapi/xzar-si-account-api-openapi.yml
- filename: xzar-si-requests-api-openapi.yml
  format: yaml
  label: Xzar Network Requests API
  slug: xzar-si-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xzar-si/openapi/xzar-si-requests-api-openapi.yml
- filename: xzar-si-tasks-api-openapi.yml
  format: yaml
  label: Xzar Network Tasks API
  slug: xzar-si-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xzar-si/openapi/xzar-si-tasks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: xzar.si
  spf: true
hosts:
- cert_expires: Jan 13 19:23:56 2027 GMT
  host: xzar.si
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Xzar Network Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xzar Network, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Xzar Network
provider_slug: xzar-si
slug: xzar-si-domain-security
source_filename: xzar-si-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xzar.si\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 19:23:56 2027 GMT\n  hsts: false\ndomains:\n- domain: xzar.si\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xzar-si/security/xzar-si-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Privacy
- Automotive
- Guides
- Artificial Intelligence
- Business
---
