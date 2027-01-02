---
api_specs:
- filename: pipecorn-com-accounts-api-openapi.yml
  format: yaml
  label: Pipecorn Accounts API
  slug: pipecorn-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-accounts-api-openapi.yml
- filename: pipecorn-com-enrichments-api-openapi.yml
  format: yaml
  label: Pipecorn Enrichments API
  slug: pipecorn-com-enrichments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-enrichments-api-openapi.yml
- filename: pipecorn-com-leads-api-openapi.yml
  format: yaml
  label: Pipecorn Leads API
  slug: pipecorn-com-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-leads-api-openapi.yml
- filename: pipecorn-com-lists-api-openapi.yml
  format: yaml
  label: Pipecorn Lists API
  slug: pipecorn-com-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-lists-api-openapi.yml
- filename: pipecorn-com-miscellaneous-api-openapi.yml
  format: yaml
  label: Pipecorn Miscellaneous API
  slug: pipecorn-com-miscellaneous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-miscellaneous-api-openapi.yml
- filename: pipecorn-com-personas-api-openapi.yml
  format: yaml
  label: Pipecorn Personas API
  slug: pipecorn-com-personas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-personas-api-openapi.yml
- filename: pipecorn-com-searches-api-openapi.yml
  format: yaml
  label: Pipecorn Searches API
  slug: pipecorn-com-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-searches-api-openapi.yml
- filename: pipecorn-com-signals-api-openapi.yml
  format: yaml
  label: Pipecorn Signals API
  slug: pipecorn-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-signals-api-openapi.yml
- filename: pipecorn-com-whats-app-api-openapi.yml
  format: yaml
  label: Pipecorn Whats App API
  slug: pipecorn-com-whats-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipecorn-com/openapi/pipecorn-com-whats-app-api-openapi.yml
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
  domain: pipecorn.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 17:32:39 2027 GMT
  host: pipecorn.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 11:49:24 2027 GMT
  host: docs.pipecorn.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 10 14:49:26 2027 GMT
  host: app.pipecorn.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pipecorn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pipecorn, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pipecorn
provider_slug: pipecorn-com
slug: pipecorn-com-domain-security
source_filename: pipecorn-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pipecorn.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 17:32:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.pipecorn.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 11:49:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.pipecorn.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 14:49:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pipecorn.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pipecorn-com/security/pipecorn-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- B2B
- Lead Enrichment
- Sales Automation
- Data API
---
