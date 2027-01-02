---
api_specs:
- filename: dibind-com-duty-api-openapi.yml
  format: yaml
  label: Dibblee Industries Duty API
  slug: dibind-com-duty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dibind-com/openapi/dibind-com-duty-api-openapi.yml
- filename: dibind-com-reference-api-openapi.yml
  format: yaml
  label: Dibblee Industries Reference API
  slug: dibind-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dibind-com/openapi/dibind-com-reference-api-openapi.yml
- filename: dibind-com-status-api-openapi.yml
  format: yaml
  label: Dibblee Industries Status API
  slug: dibind-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dibind-com/openapi/dibind-com-status-api-openapi.yml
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
  domain: dibind.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 02:45:35 2027 GMT
  host: dibind.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 23 01:47:09 2027 GMT
  host: daitk-tic.dibind.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Dibblee Industries Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dibblee Industries, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Dibblee Industries
provider_slug: dibind-com
slug: dibind-com-domain-security
source_filename: dibind-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dibind.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 02:45:35 2027 GMT\n  hsts: false\n- host: daitk-tic.dibind.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 01:47:09 2027 GMT\n  hsts: false\ndomains:\n- domain: dibind.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dibind-com/security/dibind-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Defence
- Supply Chain
- Marine Hardware
- NATO
- Logistics
- Artificial Intelligence
- MCP
- Canada
---
