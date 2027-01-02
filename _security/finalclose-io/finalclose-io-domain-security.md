---
api_specs:
- filename: finalclose-io-funds-api-openapi.yml
  format: yaml
  label: Final Close Funds API
  slug: finalclose-io-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finalclose-io/openapi/finalclose-io-funds-api-openapi.yml
- filename: finalclose-io-lps-api-openapi.yml
  format: yaml
  label: Final Close Lps API
  slug: finalclose-io-lps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finalclose-io/openapi/finalclose-io-lps-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: finalclose.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 18 11:41:48 2027 GMT
  host: finalclose.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Final Close Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Final Close, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Final Close
provider_slug: finalclose-io
slug: finalclose-io-domain-security
source_filename: finalclose-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: finalclose.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 11:41:48 2027 GMT\n  hsts: false\ndomains:\n- domain: finalclose.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/finalclose-io/security/finalclose-io-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Venture Capital
- Limited Partners
- Fundraising
- Private Equity
- Investor Data
- MCP
---
