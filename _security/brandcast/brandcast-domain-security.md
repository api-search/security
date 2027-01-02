---
api_specs:
- filename: brandcast-account-api-openapi.yml
  format: yaml
  label: Brandcast Account API
  slug: brandcast-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandcast/openapi/brandcast-account-api-openapi.yml
- filename: brandcast-salesforce-api-openapi.yml
  format: yaml
  label: Brandcast Salesforce API
  slug: brandcast-salesforce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandcast/openapi/brandcast-salesforce-api-openapi.yml
- filename: brandcast-templates-api-openapi.yml
  format: yaml
  label: Brandcast Templates API
  slug: brandcast-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandcast/openapi/brandcast-templates-api-openapi.yml
- filename: brandcast-websites-api-openapi.yml
  format: yaml
  label: Brandcast Websites API
  slug: brandcast-websites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brandcast/openapi/brandcast-websites-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: brandcast.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: brandcast.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 19 11:12:04 2027 GMT
  host: www.brandcast.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  5 23:59:59 2027 GMT
  host: developer.brandcast.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: api.brandcast-prod.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Brandcast Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Brandcast, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Brandcast
provider_slug: brandcast
slug: brandcast-domain-security
source_filename: brandcast-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.brandcast.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 11:12:04 2027 GMT\n  hsts: null\n- host: developer.brandcast.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.brandcast-prod.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: brandcast.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n\
  - domain: brandcast.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brandcast/security/brandcast-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Enterprise Software
- No-Code
- Website Builder
- Content Management
- Digital Experience
- Web Design
- Brand Management
---
