---
api_specs:
- filename: rootbase-jp-service-json-api-openapi.yml
  format: yaml
  label: ROOTBASE Service.json API
  slug: rootbase-jp-service-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rootbase-jp/openapi/rootbase-jp-service-json-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rootbase.jp
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 21 22:16:37 2027 GMT
  host: rootbase.jp
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ROOTBASE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ROOTBASE, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ROOTBASE
provider_slug: rootbase-jp
slug: rootbase-jp-domain-security
source_filename: rootbase-jp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rootbase.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 22:16:37 2027 GMT\n  hsts: false\ndomains:\n- domain: rootbase.jp\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rootbase-jp/security/rootbase-jp-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Field Service Management
- Japan
- AI Agents
- A2A
- MCP
- Web Design
---
