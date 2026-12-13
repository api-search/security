---
api_specs:
- filename: msnr-create-jp-openapi.yml
  format: yaml
  label: Symbiosis Agora Public API
  slug: symbiosis-agora-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/msnr-create-jp/openapi/msnr-create-jp-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: msnr-create.jp
  spf: true
hosts:
- cert_expires: Jan 18 01:33:08 2027 GMT
  host: msnr-create.jp
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 23 09:43:06 2027 GMT
  host: symbiosis.msnr-create.jp
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MSNR Create Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MSNR Create, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: MSNR Create
provider_slug: msnr-create-jp
slug: msnr-create-jp-domain-security
source_filename: msnr-create-jp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: msnr-create.jp\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 01:33:08 2027 GMT\n  hsts: false\n- host: symbiosis.msnr-create.jp\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 09:43:06 2027 GMT\n  hsts: false\ndomains:\n- domain: msnr-create.jp\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/msnr-create-jp/security/msnr-create-jp-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Artificial Intelligence
- Music
- Creative
- Japan
- MCP
- Agents
- OpenAPI
---
