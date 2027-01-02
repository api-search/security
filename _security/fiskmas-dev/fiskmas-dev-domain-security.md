---
api_specs:
- filename: fiskmas-dev-openapi-generated.yml
  format: yaml
  label: Fiskmås API
  slug: fiskmas-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiskmas-dev/openapi/_ae-authored/fiskmas-dev-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fiskmas.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  7 20:08:45 2027 GMT
  host: fiskmas.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 20:07:29 2027 GMT
  host: apidocs.fiskmas.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fiskmås Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fiskmås, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Fiskmås
provider_slug: fiskmas-dev
slug: fiskmas-dev-domain-security
source_filename: fiskmas-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fiskmas.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 20:08:45 2027 GMT\n  hsts: false\n- host: apidocs.fiskmas.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 20:07:29 2027 GMT\n  hsts: false\ndomains:\n- domain: fiskmas.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fiskmas-dev/security/fiskmas-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Hosting
- Platform
- MCP
- Agents
---
