---
api_specs:
- filename: nsgoods-org-health-api-openapi.yml
  format: yaml
  label: nsgoods-org Health API
  slug: nsgoods-org-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nsgoods-org/openapi/nsgoods-org-health-api-openapi.yml
- filename: nsgoods-org-payable-api-openapi.yml
  format: yaml
  label: nsgoods-org Payable API
  slug: nsgoods-org-payable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nsgoods-org/openapi/nsgoods-org-payable-api-openapi.yml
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
  domain: nsgoods.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 11 10:36:00 2027 GMT
  host: nsgoods.org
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
- cert_expires: Jan 16 22:56:36 2027 GMT
  host: payable.nsgoods.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: nsgoods-org Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for nsgoods-org, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: nsgoods-org
provider_slug: nsgoods-org
slug: nsgoods-org-domain-security
source_filename: nsgoods-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nsgoods.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 10:36:00 2027 GMT\n  hsts: false\n- host: payable.nsgoods.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 22:56:36 2027 GMT\n  hsts: null\ndomains:\n- domain: nsgoods.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nsgoods-org/security/nsgoods-org-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Finance
- Blockchain
- Data
- Services
- Company
---
