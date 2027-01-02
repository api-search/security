---
api_specs:
- filename: 360giving-org-grants-made-api-openapi.yml
  format: yaml
  label: 360Giving Grants Made API
  slug: 360giving-org-grants-made-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/360giving-org/openapi/360giving-org-grants-made-api-openapi.yml
- filename: 360giving-org-grants-received-api-openapi.yml
  format: yaml
  label: 360Giving Grants Received API
  slug: 360giving-org-grants-received-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/360giving-org/openapi/360giving-org-grants-received-api-openapi.yml
- filename: 360giving-org-org-api-openapi.yml
  format: yaml
  label: 360Giving Org API
  slug: 360giving-org-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/360giving-org/openapi/360giving-org-org-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 360giving.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 15 04:52:53 2027 GMT
  host: 360giving.org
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
name: 360Giving Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 360Giving, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: 360Giving
provider_slug: 360giving-org
slug: 360giving-org-domain-security
source_filename: 360giving-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 360giving.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 04:52:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: 360giving.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/360giving-org/security/360giving-org-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Philanthropy
- Grants
- Open Data
- Charity
- Nonprofit
- Data Standards
- United Kingdom
---
