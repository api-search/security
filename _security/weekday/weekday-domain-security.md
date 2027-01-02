---
api_specs:
- filename: weekday-account-api-openapi.yml
  format: yaml
  label: Weekday Account API
  slug: weekday-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weekday/openapi/weekday-account-api-openapi.yml
- filename: weekday-contact-apis-api-openapi.yml
  format: yaml
  label: Weekday Contact APIs API
  slug: weekday-contact-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weekday/openapi/weekday-contact-apis-api-openapi.yml
- filename: weekday-fetchpersonalemail-api-openapi.yml
  format: yaml
  label: Weekday Fetch Personal Email API
  slug: weekday-fetchpersonalemail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weekday/openapi/weekday-fetchpersonalemail-api-openapi.yml
- filename: weekday-fetchphonenumber-api-openapi.yml
  format: yaml
  label: Weekday Fetch Phone Number API
  slug: weekday-fetchphonenumber-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weekday/openapi/weekday-fetchphonenumber-api-openapi.yml
- filename: weekday-check-balance-api-openapi.yml
  format: yaml
  label: Weekday Check Balance API
  slug: weekday-check-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weekday/openapi/weekday-check-balance-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: weekday.works
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Apr 13 03:35:59 2027 GMT
  host: weekday.works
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
name: Weekday Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Weekday, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Weekday
provider_slug: weekday
slug: weekday-domain-security
source_filename: weekday-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: weekday.works\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 13 03:35:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: weekday.works\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/weekday/security/weekday-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Recruiting
- AI Recruiting
- Talent Marketplace
- Outbound sourcing
- Hiring tools
- Contact Enrichment
---
