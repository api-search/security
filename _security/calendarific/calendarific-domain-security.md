---
api_specs:
- filename: calendarific-countries-api-openapi.yml
  format: yaml
  label: Calendarific Countries API
  slug: calendarific-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendarific/openapi/calendarific-countries-api-openapi.yml
- filename: calendarific-holidays-api-openapi.yml
  format: yaml
  label: Calendarific Holidays API
  slug: calendarific-holidays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendarific/openapi/calendarific-holidays-api-openapi.yml
- filename: calendarific-languages-api-openapi.yml
  format: yaml
  label: Calendarific Languages API
  slug: calendarific-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendarific/openapi/calendarific-languages-api-openapi.yml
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
  domain: calendarific.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  9 16:21:26 2027 GMT
  host: calendarific.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Calendarific Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Calendarific, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Calendarific
provider_slug: calendarific
slug: calendarific-domain-security
source_filename: calendarific-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: calendarific.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 16:21:26 2027 GMT\n  hsts: false\ndomains:\n- domain: calendarific.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/calendarific/security/calendarific-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Calendar
- Public APIs
- Holidays
- Worldwide
- Localization
---
