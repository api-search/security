---
api_specs:
- filename: lumethic-com-api-keys-api-openapi.yml
  format: yaml
  label: Lumethic API Keys API
  slug: lumethic-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumethic-com/openapi/lumethic-com-api-keys-api-openapi.yml
- filename: lumethic-com-marketplace-api-openapi.yml
  format: yaml
  label: Lumethic Marketplace API
  slug: lumethic-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumethic-com/openapi/lumethic-com-marketplace-api-openapi.yml
- filename: lumethic-com-public-access-api-openapi.yml
  format: yaml
  label: Lumethic Public Access API
  slug: lumethic-com-public-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumethic-com/openapi/lumethic-com-public-access-api-openapi.yml
- filename: lumethic-com-requests-api-openapi.yml
  format: yaml
  label: Lumethic Requests API
  slug: lumethic-com-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumethic-com/openapi/lumethic-com-requests-api-openapi.yml
- filename: lumethic-com-tags-api-openapi.yml
  format: yaml
  label: Lumethic Tags API
  slug: lumethic-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumethic-com/openapi/lumethic-com-tags-api-openapi.yml
- filename: lumethic-com-verifications-api-openapi.yml
  format: yaml
  label: Lumethic Verifications API
  slug: lumethic-com-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumethic-com/openapi/lumethic-com-verifications-api-openapi.yml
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
  domain: lumethic.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 12:51:41 2027 GMT
  host: lumethic.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 07:38:08 2027 GMT
  host: www.lumethic.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 24 23:59:59 2027 GMT
  host: api.lumethic.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lumethic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lumethic, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Lumethic
provider_slug: lumethic-com
slug: lumethic-com-domain-security
source_filename: lumethic-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lumethic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 12:51:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.lumethic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 07:38:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.lumethic.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: lumethic.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lumethic-com/security/lumethic-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Photo Verification
- Image Authentication
- AI Detection
- Forensic Analysis
- Media Integrity
---
