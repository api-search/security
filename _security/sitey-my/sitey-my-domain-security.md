---
api_specs:
- filename: sitey-my-check-api-openapi.yml
  format: yaml
  label: sitey-my Check API
  slug: sitey-my-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitey-my/openapi/sitey-my-check-api-openapi.yml
- filename: sitey-my-domains-api-openapi.yml
  format: yaml
  label: sitey-my Domains API
  slug: sitey-my-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitey-my/openapi/sitey-my-domains-api-openapi.yml
- filename: sitey-my-subdomains-api-openapi.yml
  format: yaml
  label: sitey-my Subdomains API
  slug: sitey-my-subdomains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitey-my/openapi/sitey-my-subdomains-api-openapi.yml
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
  domain: sitey.my
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 21:32:01 2027 GMT
  host: sitey.my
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
name: sitey-my Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for sitey-my, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: sitey-my
provider_slug: sitey-my
slug: sitey-my-domain-security
source_filename: sitey-my-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sitey.my\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 21:32:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sitey.my\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sitey-my/security/sitey-my-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Website Builder
- No Sign Up
- Sub Domain
- MCP
---
