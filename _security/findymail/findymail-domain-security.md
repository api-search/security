---
api_specs:
- filename: findymail-contacts-api-openapi.yml
  format: yaml
  label: Findymail Contacts API
  slug: findymail-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findymail/openapi/findymail-contacts-api-openapi.yml
- filename: findymail-email-finder-api-openapi.yml
  format: yaml
  label: Findymail Email Finder API
  slug: findymail-email-finder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findymail/openapi/findymail-email-finder-api-openapi.yml
- filename: findymail-email-verifier-api-openapi.yml
  format: yaml
  label: Findymail Email Verifier API
  slug: findymail-email-verifier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findymail/openapi/findymail-email-verifier-api-openapi.yml
- filename: findymail-exclusion-lists-api-openapi.yml
  format: yaml
  label: Findymail Exclusion Lists API
  slug: findymail-exclusion-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findymail/openapi/findymail-exclusion-lists-api-openapi.yml
- filename: findymail-intellimatch-api-openapi.yml
  format: yaml
  label: Findymail Intellimatch API
  slug: findymail-intellimatch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findymail/openapi/findymail-intellimatch-api-openapi.yml
- filename: findymail-misc-api-openapi.yml
  format: yaml
  label: Findymail Misc API
  slug: findymail-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findymail/openapi/findymail-misc-api-openapi.yml
- filename: findymail-phone-finder-api-openapi.yml
  format: yaml
  label: Findymail Phone Finder API
  slug: findymail-phone-finder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findymail/openapi/findymail-phone-finder-api-openapi.yml
- filename: findymail-signals-api-openapi.yml
  format: yaml
  label: Findymail Signals API
  slug: findymail-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findymail/openapi/findymail-signals-api-openapi.yml
- filename: findymail-technologies-api-openapi.yml
  format: yaml
  label: Findymail Technologies API
  slug: findymail-technologies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findymail/openapi/findymail-technologies-api-openapi.yml
- filename: findymail-usage-api-openapi.yml
  format: yaml
  label: Findymail Usage API
  slug: findymail-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findymail/openapi/findymail-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: findymail.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
hosts:
- cert_expires: Jan 19 17:48:07 2027 GMT
  host: findymail.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 15 03:57:46 2027 GMT
  host: app.findymail.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Findymail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Findymail, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Findymail
provider_slug: findymail
slug: findymail-domain-security
source_filename: findymail-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: findymail.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 17:48:07 2027 GMT\n  hsts: null\n- host: app.findymail.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 03:57:46 2027 GMT\n  hsts: null\ndomains:\n- domain: findymail.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/findymail/security/findymail-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Email Finder
- B2B Data
- Lead Generation
---
