---
api_specs:
- filename: assay-systems-com-free-api-openapi.yml
  format: yaml
  label: Assay Systems Free API
  slug: assay-systems-com-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assay-systems-com/openapi/assay-systems-com-free-api-openapi.yml
- filename: assay-systems-com-paid-api-openapi.yml
  format: yaml
  label: Assay Systems Paid API
  slug: assay-systems-com-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assay-systems-com/openapi/assay-systems-com-paid-api-openapi.yml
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
  domain: assay-systems.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
hosts:
- cert_expires: Feb 15 08:02:00 2027 GMT
  host: assay-systems.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Assay Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Assay Systems, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Assay Systems
provider_slug: assay-systems-com
slug: assay-systems-com-domain-security
source_filename: assay-systems-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: assay-systems.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 08:02:00 2027 GMT\n  hsts: false\ndomains:\n- domain: assay-systems.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/assay-systems-com/security/assay-systems-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Government
- Contracts
- Intelligence
- Data
- Canada
---
