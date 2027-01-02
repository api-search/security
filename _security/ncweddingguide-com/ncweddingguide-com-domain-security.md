---
api_specs:
- filename: ncweddingguide-com-directory-api-openapi.yml
  format: yaml
  label: NC Wedding Guide Directory API
  slug: ncweddingguide-com-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncweddingguide-com/openapi/ncweddingguide-com-directory-api-openapi.yml
- filename: ncweddingguide-com-inquiries-api-openapi.yml
  format: yaml
  label: NC Wedding Guide Inquiries API
  slug: ncweddingguide-com-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncweddingguide-com/openapi/ncweddingguide-com-inquiries-api-openapi.yml
- filename: ncweddingguide-com-vendors-api-openapi.yml
  format: yaml
  label: NC Wedding Guide Vendors API
  slug: ncweddingguide-com-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ncweddingguide-com/openapi/ncweddingguide-com-vendors-api-openapi.yml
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
  domain: ncweddingguide.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 15:24:59 2027 GMT
  host: www.ncweddingguide.com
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
name: NC Wedding Guide Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NC Wedding Guide, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: NC Wedding Guide
provider_slug: ncweddingguide-com
slug: ncweddingguide-com-domain-security
source_filename: ncweddingguide-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ncweddingguide.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 15:24:59 2027 GMT\n  hsts: false\ndomains:\n- domain: ncweddingguide.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ncweddingguide-com/security/ncweddingguide-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Wedding
- Directory
- North Carolina
- Vendors
- Planning
---
