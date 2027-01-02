---
api_specs:
- filename: passbase-identity-api-openapi.yml
  format: yaml
  label: Passbase Identity API
  slug: passbase-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passbase/openapi/passbase-identity-api-openapi.yml
- filename: passbase-project-api-openapi.yml
  format: yaml
  label: Passbase Project API
  slug: passbase-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passbase/openapi/passbase-project-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: passbase.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 15 23:59:59 2027 GMT
  host: www.passbase.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.passbase.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Passbase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Passbase, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Passbase
provider_slug: passbase
slug: passbase-domain-security
source_filename: passbase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.passbase.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.passbase.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: passbase.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/passbase/security/passbase-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Security
- Identity Verification
- KYC
- Biometrics
- Authentication
- Identity
- Compliance
---
