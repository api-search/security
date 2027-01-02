---
api_specs:
- filename: plyrium-com-discovery-api-openapi.yml
  format: yaml
  label: Plyrium Discovery API
  slug: plyrium-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plyrium-com/openapi/plyrium-com-discovery-api-openapi.yml
- filename: plyrium-com-purchase-api-openapi.yml
  format: yaml
  label: Plyrium Purchase API
  slug: plyrium-com-purchase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plyrium-com/openapi/plyrium-com-purchase-api-openapi.yml
- filename: plyrium-com-verification-api-openapi.yml
  format: yaml
  label: Plyrium Verification API
  slug: plyrium-com-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plyrium-com/openapi/plyrium-com-verification-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: plyrium.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan 27 13:57:51 2027 GMT
  host: plyrium.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 13:57:51 2027 GMT
  host: www.plyrium.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 13:57:51 2027 GMT
  host: vouchspec.plyrium.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Plyrium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Plyrium, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Plyrium
provider_slug: plyrium-com
slug: plyrium-com-domain-security
source_filename: plyrium-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: plyrium.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 13:57:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.plyrium.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 13:57:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: vouchspec.plyrium.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 13:57:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: plyrium.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plyrium-com/security/plyrium-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Agent Skills
- Supply Chain Security
- Software Provenance
- x402
- Agentic Commerce
- A2A
- MCP
- Field Service Management
- Home Services
---
