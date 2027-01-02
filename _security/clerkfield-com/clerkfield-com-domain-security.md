---
api_specs:
- filename: clerkfield-com-account-api-openapi.yml
  format: yaml
  label: Clerkfield Account API
  slug: clerkfield-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerkfield-com/openapi/clerkfield-com-account-api-openapi.yml
- filename: clerkfield-com-business-verification-api-openapi.yml
  format: yaml
  label: Clerkfield Business verification API
  slug: clerkfield-com-business-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerkfield-com/openapi/clerkfield-com-business-verification-api-openapi.yml
- filename: clerkfield-com-coverage-api-openapi.yml
  format: yaml
  label: Clerkfield Coverage API
  slug: clerkfield-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerkfield-com/openapi/clerkfield-com-coverage-api-openapi.yml
- filename: clerkfield-com-ucc-liens-api-openapi.yml
  format: yaml
  label: Clerkfield UCC liens API
  slug: clerkfield-com-ucc-liens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clerkfield-com/openapi/clerkfield-com-ucc-liens-api-openapi.yml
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
  domain: clerkfield.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 18:51:00 2027 GMT
  host: clerkfield.com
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
name: Clerkfield Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clerkfield, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Clerkfield
provider_slug: clerkfield-com
slug: clerkfield-com-domain-security
source_filename: clerkfield-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: clerkfield.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 18:51:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: clerkfield.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clerkfield-com/security/clerkfield-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Business Verification
- UCC lien search
- MCA funding
- Compliance
- Underwriting
- State Records
- KYB
- MCP
---
