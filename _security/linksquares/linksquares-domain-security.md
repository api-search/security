---
api_specs:
- filename: linksquares-account-api-openapi.yml
  format: yaml
  label: LinkSquares Account API
  slug: linksquares-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linksquares/openapi/linksquares-account-api-openapi.yml
- filename: linksquares-agreements-api-openapi.yml
  format: yaml
  label: LinkSquares Agreements API
  slug: linksquares-agreements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linksquares/openapi/linksquares-agreements-api-openapi.yml
- filename: linksquares-attachments-api-openapi.yml
  format: yaml
  label: LinkSquares Attachments API
  slug: linksquares-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linksquares/openapi/linksquares-attachments-api-openapi.yml
- filename: linksquares-finalize-api-openapi.yml
  format: yaml
  label: LinkSquares Finalize API
  slug: linksquares-finalize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linksquares/openapi/linksquares-finalize-api-openapi.yml
- filename: linksquares-metadata-and-smart-values-api-openapi.yml
  format: yaml
  label: LinkSquares Metadata and Smart Values API
  slug: linksquares-metadata-and-smart-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linksquares/openapi/linksquares-metadata-and-smart-values-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: linksquares.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - dropbox
  - google
hosts:
- cert_expires: Jan 28 18:01:55 2027 GMT
  host: linksquares.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 15:28:04 2027 GMT
  host: help.linksquares.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: api.linksquares.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LinkSquares Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LinkSquares, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: LinkSquares
provider_slug: linksquares
slug: linksquares-domain-security
source_filename: linksquares-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: linksquares.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 18:01:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: help.linksquares.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 15:28:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.linksquares.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: linksquares.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - dropbox\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/linksquares/security/linksquares-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Contract Management
- Contract Lifecycle Management
- Contracts
- Artificial Intelligence
- Legal
- Agreements
- Document Management
- Contract Analytics
---
