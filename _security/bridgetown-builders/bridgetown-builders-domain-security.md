---
api_specs:
- filename: bridgetown-builders-core-openapi-generated.yml
  format: yaml
  label: Bridge Town core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridgetown-builders/openapi/_ae-authored/bridgetown-builders-core-openapi-generated.yml
- filename: bridgetown-builders-getting-started-openapi-generated.yml
  format: yaml
  label: Bridge Town getting started API
  slug: getting-started-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridgetown-builders/openapi/_ae-authored/bridgetown-builders-getting-started-openapi-generated.yml
- filename: bridgetown-builders-guides-openapi-generated.yml
  format: yaml
  label: Bridge Town guides API
  slug: guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bridgetown-builders/openapi/_ae-authored/bridgetown-builders-guides-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bridgetown.builders
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 17:11:02 2027 GMT
  host: bridgetown.builders
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 04:43:39 2027 GMT
  host: www.bridgetown.builders
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 18:54:42 2027 GMT
  host: api.bridgetown.builders
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bridge Town Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bridge Town, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Bridge Town
provider_slug: bridgetown-builders
slug: bridgetown-builders-domain-security
source_filename: bridgetown-builders-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bridgetown.builders\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 17:11:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.bridgetown.builders\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 04:43:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.bridgetown.builders\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 18:54:42 2027 GMT\n  hsts: null\ndomains:\n- domain: bridgetown.builders\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bridgetown-builders/security/bridgetown-builders-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Finance
- Artificial Intelligence
- FP&A
- Collaboration
- Version Control
- Company
---
