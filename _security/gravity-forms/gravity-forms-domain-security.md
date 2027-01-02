---
api_specs:
- filename: gravity-forms-entries-api-openapi.yml
  format: yaml
  label: Gravity Forms Entries API
  slug: gravity-forms-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gravity-forms/openapi/gravity-forms-entries-api-openapi.yml
- filename: gravity-forms-feeds-api-openapi.yml
  format: yaml
  label: Gravity Forms Feeds API
  slug: gravity-forms-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gravity-forms/openapi/gravity-forms-feeds-api-openapi.yml
- filename: gravity-forms-forms-api-openapi.yml
  format: yaml
  label: Gravity Forms API
  slug: gravity-forms-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gravity-forms/openapi/gravity-forms-forms-api-openapi.yml
- filename: gravity-forms-notifications-api-openapi.yml
  format: yaml
  label: Gravity Forms Notifications API
  slug: gravity-forms-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gravity-forms/openapi/gravity-forms-notifications-api-openapi.yml
- filename: gravity-forms-results-api-openapi.yml
  format: yaml
  label: Gravity Forms Results API
  slug: gravity-forms-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gravity-forms/openapi/gravity-forms-results-api-openapi.yml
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
  domain: gravityforms.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: your-wordpress-site.example
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  1 15:34:21 2027 GMT
  host: www.gravityforms.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  1 15:34:21 2027 GMT
  host: docs.gravityforms.com
  hsts: true
  hsts_max_age: 604800
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: your-wordpress-site.example
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gravity Forms Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gravity Forms, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Gravity Forms
provider_slug: gravity-forms
slug: gravity-forms-domain-security
source_filename: gravity-forms-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gravityforms.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 15:34:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.gravityforms.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 15:34:21 2027 GMT\n  hsts: true\n  hsts_max_age: 604800\n- host: your-wordpress-site.example\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: gravityforms.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n \
  \ dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: your-wordpress-site.example\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gravity-forms/security/gravity-forms-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- WordPress
- Forms
- Form Builder
- Surveys
- Workflows
- Plugins
---
