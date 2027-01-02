---
api_specs:
- filename: pagetool-io-account-api-openapi.yml
  format: yaml
  label: Pagetool Account API
  slug: pagetool-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagetool-io/openapi/pagetool-io-account-api-openapi.yml
- filename: pagetool-io-build-api-openapi.yml
  format: yaml
  label: Pagetool Build API
  slug: pagetool-io-build-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagetool-io/openapi/pagetool-io-build-api-openapi.yml
- filename: pagetool-io-payment-api-openapi.yml
  format: yaml
  label: Pagetool Payment API
  slug: pagetool-io-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagetool-io/openapi/pagetool-io-payment-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pagetool.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 27 04:38:49 2027 GMT
  host: pagetool.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pagetool Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pagetool, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Pagetool
provider_slug: pagetool-io
slug: pagetool-io-domain-security
source_filename: pagetool-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pagetool.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 04:38:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pagetool.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pagetool-io/security/pagetool-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Website Builder
- Web Hosting
- Artificial Intelligence
- MCP
- Domains
- No-Code
- Agents
---
