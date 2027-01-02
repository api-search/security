---
api_specs:
- filename: lookupscout-com-account-api-openapi.yml
  format: yaml
  label: Lookupscout Account API
  slug: lookupscout-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lookupscout-com/openapi/lookupscout-com-account-api-openapi.yml
- filename: lookupscout-com-bulk-jobs-api-openapi.yml
  format: yaml
  label: Lookupscout Bulk jobs API
  slug: lookupscout-com-bulk-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lookupscout-com/openapi/lookupscout-com-bulk-jobs-api-openapi.yml
- filename: lookupscout-com-lookups-api-openapi.yml
  format: yaml
  label: Lookupscout Lookups API
  slug: lookupscout-com-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lookupscout-com/openapi/lookupscout-com-lookups-api-openapi.yml
- filename: lookupscout-com-webhooks-api-openapi.yml
  format: yaml
  label: Lookupscout Webhooks API
  slug: lookupscout-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lookupscout-com/openapi/lookupscout-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lookupscout.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
hosts:
- cert_expires: Mar 19 11:42:32 2027 GMT
  host: lookupscout.com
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
name: Lookupscout Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lookupscout, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Lookupscout
provider_slug: lookupscout-com
slug: lookupscout-com-domain-security
source_filename: lookupscout-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lookupscout.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 11:42:32 2027 GMT\n  hsts: false\ndomains:\n- domain: lookupscout.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lookupscout-com/security/lookupscout-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Phone Validation
- Email Verification
- IP Lookup
- Lead Generation
- Call teams
- SaaS founders
---
