---
api_specs:
- filename: scaledlegal-io-account-api-openapi.yml
  format: yaml
  label: Atticus by Scaled Legal Account API
  slug: scaledlegal-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledlegal-io/openapi/scaledlegal-io-account-api-openapi.yml
- filename: scaledlegal-io-billing-api-openapi.yml
  format: yaml
  label: Atticus by Scaled Legal Billing API
  slug: scaledlegal-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledlegal-io/openapi/scaledlegal-io-billing-api-openapi.yml
- filename: scaledlegal-io-deadlines-api-openapi.yml
  format: yaml
  label: Atticus by Scaled Legal Deadlines API
  slug: scaledlegal-io-deadlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledlegal-io/openapi/scaledlegal-io-deadlines-api-openapi.yml
- filename: scaledlegal-io-entries-api-openapi.yml
  format: yaml
  label: Atticus by Scaled Legal Entries API
  slug: scaledlegal-io-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledlegal-io/openapi/scaledlegal-io-entries-api-openapi.yml
- filename: scaledlegal-io-feedback-api-openapi.yml
  format: yaml
  label: Atticus by Scaled Legal Feedback API
  slug: scaledlegal-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledlegal-io/openapi/scaledlegal-io-feedback-api-openapi.yml
- filename: scaledlegal-io-litigators-api-openapi.yml
  format: yaml
  label: Atticus by Scaled Legal Litigators API
  slug: scaledlegal-io-litigators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledlegal-io/openapi/scaledlegal-io-litigators-api-openapi.yml
- filename: scaledlegal-io-practitioner-notes-api-openapi.yml
  format: yaml
  label: Atticus by Scaled Legal Practitioner Notes API
  slug: scaledlegal-io-practitioner-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledlegal-io/openapi/scaledlegal-io-practitioner-notes-api-openapi.yml
- filename: scaledlegal-io-search-api-openapi.yml
  format: yaml
  label: Atticus by Scaled Legal Search API
  slug: scaledlegal-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledlegal-io/openapi/scaledlegal-io-search-api-openapi.yml
- filename: scaledlegal-io-watches-api-openapi.yml
  format: yaml
  label: Atticus by Scaled Legal Watches API
  slug: scaledlegal-io-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledlegal-io/openapi/scaledlegal-io-watches-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-28'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: scaledlegal.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 01:31:06 2027 GMT
  host: scaledlegal.io
  hsts: true
  hsts_max_age: 15552000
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
name: Atticus by Scaled Legal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Atticus by Scaled Legal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Atticus by Scaled Legal
provider_slug: scaledlegal-io
slug: scaledlegal-io-domain-security
source_filename: scaledlegal-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scaledlegal.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 01:31:06 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: scaledlegal.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scaledlegal-io/security/scaledlegal-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
