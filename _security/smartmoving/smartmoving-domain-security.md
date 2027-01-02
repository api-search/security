---
api_specs:
- filename: smartmoving-customers-api-openapi.yml
  format: yaml
  label: SmartMoving Customers API
  slug: smartmoving-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartmoving/openapi/smartmoving-customers-api-openapi.yml
- filename: smartmoving-jobs-api-openapi.yml
  format: yaml
  label: SmartMoving Jobs API
  slug: smartmoving-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartmoving/openapi/smartmoving-jobs-api-openapi.yml
- filename: smartmoving-lead-provider-api-openapi.yml
  format: yaml
  label: SmartMoving Lead Provider API
  slug: smartmoving-lead-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartmoving/openapi/smartmoving-lead-provider-api-openapi.yml
- filename: smartmoving-leads-api-openapi.yml
  format: yaml
  label: SmartMoving Leads API
  slug: smartmoving-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartmoving/openapi/smartmoving-leads-api-openapi.yml
- filename: smartmoving-opportunities-api-openapi.yml
  format: yaml
  label: SmartMoving Opportunities API
  slug: smartmoving-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartmoving/openapi/smartmoving-opportunities-api-openapi.yml
- filename: smartmoving-reference-data-api-openapi.yml
  format: yaml
  label: SmartMoving Reference Data API
  slug: smartmoving-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartmoving/openapi/smartmoving-reference-data-api-openapi.yml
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
  domain: smartmoving.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: azure-api.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  7 09:45:44 2027 GMT
  host: www.smartmoving.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 28 01:04:37 2027 GMT
  host: smartmoving-prod-api-management.developer.azure-api.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 29 23:59:59 2027 GMT
  host: api.smartmoving.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SmartMoving Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SmartMoving, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SmartMoving
provider_slug: smartmoving
slug: smartmoving-domain-security
source_filename: smartmoving-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.smartmoving.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 09:45:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: smartmoving-prod-api-management.developer.azure-api.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 01:04:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.smartmoving.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 29 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: smartmoving.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: azure-api.net\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smartmoving/security/smartmoving-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Moving Software
- CRM
- Field Service Management
- Moving Company
- Lead Management
- Dispatch
---
