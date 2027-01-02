---
api_specs:
- filename: piotrr-com-mcp-api-openapi.yml
  format: yaml
  label: Piotrr MCP API
  slug: piotrr-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/piotrr-com/openapi/piotrr-com-mcp-api-openapi.yml
- filename: piotrr-com-public-api-openapi.yml
  format: yaml
  label: Piotrr Public API
  slug: piotrr-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/piotrr-com/openapi/piotrr-com-public-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: piotrr.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 21 01:53:50 2027 GMT
  host: piotrr.com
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
name: Piotrr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Piotrr, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Piotrr
provider_slug: piotrr-com
slug: piotrr-com-domain-security
source_filename: piotrr-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: piotrr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 01:53:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: piotrr.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/piotrr-com/security/piotrr-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Manufacturing
- Services
- EU Trade
- Contract Manufacturing
---
