---
api_specs:
- filename: par-technology-auth-api-openapi.yml
  format: yaml
  label: PAR Technology Auth API
  slug: par-technology-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/par-technology/openapi/par-technology-auth-api-openapi.yml
- filename: par-technology-discounts-api-openapi.yml
  format: yaml
  label: PAR Technology Discounts API
  slug: par-technology-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/par-technology/openapi/par-technology-discounts-api-openapi.yml
- filename: par-technology-pos-api-openapi.yml
  format: yaml
  label: PAR Technology Pos API
  slug: par-technology-pos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/par-technology/openapi/par-technology-pos-api-openapi.yml
- filename: par-technology-redemptions-api-openapi.yml
  format: yaml
  label: PAR Technology Redemptions API
  slug: par-technology-redemptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/par-technology/openapi/par-technology-redemptions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: partech.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - miro
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: punchh.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb 16 04:23:35 2027 GMT
  host: partech.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 20:51:03 2027 GMT
  host: developers.partech.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: server_name_goes_here.punchh.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PAR Technology Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PAR Technology, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PAR Technology
provider_slug: par-technology
slug: par-technology-domain-security
source_filename: par-technology-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: partech.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 04:23:35 2027 GMT\n  hsts: false\n- host: developers.partech.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 20:51:03 2027 GMT\n  hsts: false\n- host: server_name_goes_here.punchh.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: partech.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: punchh.com\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/par-technology/security/par-technology-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Hospitality
- Point-of-Sale
- Loyalty
- Retail
---
