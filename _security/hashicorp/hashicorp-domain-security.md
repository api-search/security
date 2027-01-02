---
api_specs:
- filename: hashicorp-auth-api-openapi.yml
  format: yaml
  label: HashiCorp Auth API
  slug: hashicorp-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashicorp/openapi/hashicorp-auth-api-openapi.yml
- filename: hashicorp-identity-api-openapi.yml
  format: yaml
  label: HashiCorp Identity API
  slug: hashicorp-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashicorp/openapi/hashicorp-identity-api-openapi.yml
- filename: hashicorp-secrets-api-openapi.yml
  format: yaml
  label: HashiCorp Secrets API
  slug: hashicorp-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashicorp/openapi/hashicorp-secrets-api-openapi.yml
- filename: hashicorp-system-api-openapi.yml
  format: yaml
  label: HashiCorp System API
  slug: hashicorp-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashicorp/openapi/hashicorp-system-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hashicorp.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - docusign
  - dropbox
  - google
  - stripe
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: terraform.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 22:51:47 2027 GMT
  host: hashicorp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 09:36:01 2027 GMT
  host: developer.hashicorp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: app.terraform.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: HashiCorp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HashiCorp, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: HashiCorp
provider_slug: hashicorp
slug: hashicorp-domain-security
source_filename: hashicorp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hashicorp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 22:51:47 2027 GMT\n  hsts: null\n- host: developer.hashicorp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 09:36:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.terraform.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hashicorp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - dropbox\n  - google\n  - stripe\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: terraform.io\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hashicorp/security/hashicorp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud
- DevOps
- Infrastructure
- Platform
---
