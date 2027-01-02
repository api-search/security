---
api_specs:
- filename: pumpgtm-com-account-api-openapi.yml
  format: yaml
  label: PumpGTM Account API
  slug: pumpgtm-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pumpgtm-com/openapi/pumpgtm-com-account-api-openapi.yml
- filename: pumpgtm-com-leads-api-openapi.yml
  format: yaml
  label: PumpGTM Leads API
  slug: pumpgtm-com-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pumpgtm-com/openapi/pumpgtm-com-leads-api-openapi.yml
- filename: pumpgtm-com-manual-review-api-openapi.yml
  format: yaml
  label: PumpGTM Manual review API
  slug: pumpgtm-com-manual-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pumpgtm-com/openapi/pumpgtm-com-manual-review-api-openapi.yml
- filename: pumpgtm-com-partner-api-openapi.yml
  format: yaml
  label: PumpGTM Partner API
  slug: pumpgtm-com-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pumpgtm-com/openapi/pumpgtm-com-partner-api-openapi.yml
- filename: pumpgtm-com-people-search-api-openapi.yml
  format: yaml
  label: PumpGTM People search API
  slug: pumpgtm-com-people-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pumpgtm-com/openapi/pumpgtm-com-people-search-api-openapi.yml
- filename: pumpgtm-com-plays-api-openapi.yml
  format: yaml
  label: PumpGTM Plays API
  slug: pumpgtm-com-plays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pumpgtm-com/openapi/pumpgtm-com-plays-api-openapi.yml
- filename: pumpgtm-com-replies-api-openapi.yml
  format: yaml
  label: PumpGTM Replies API
  slug: pumpgtm-com-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pumpgtm-com/openapi/pumpgtm-com-replies-api-openapi.yml
- filename: pumpgtm-com-results-api-openapi.yml
  format: yaml
  label: PumpGTM Results API
  slug: pumpgtm-com-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pumpgtm-com/openapi/pumpgtm-com-results-api-openapi.yml
- filename: pumpgtm-com-sequences-api-openapi.yml
  format: yaml
  label: PumpGTM Sequences API
  slug: pumpgtm-com-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pumpgtm-com/openapi/pumpgtm-com-sequences-api-openapi.yml
- filename: pumpgtm-com-webhooks-api-openapi.yml
  format: yaml
  label: PumpGTM Webhooks API
  slug: pumpgtm-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pumpgtm-com/openapi/pumpgtm-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pumpgtm.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb  4 17:17:11 2027 GMT
  host: pumpgtm.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 17:17:11 2027 GMT
  host: app.pumpgtm.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PumpGTM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PumpGTM, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PumpGTM
provider_slug: pumpgtm-com
slug: pumpgtm-com-domain-security
source_filename: pumpgtm-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pumpgtm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 17:17:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.pumpgtm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 17:17:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pumpgtm.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pumpgtm-com/security/pumpgtm-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Sales
- Outbound
- Startups
- Automation
---
