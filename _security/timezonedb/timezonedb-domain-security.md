---
api_specs:
- filename: timezonedb-conversion-api-openapi.yml
  format: yaml
  label: TimezoneDB Conversion API
  slug: timezonedb-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timezonedb/openapi/timezonedb-conversion-api-openapi.yml
- filename: timezonedb-timezones-api-openapi.yml
  format: yaml
  label: TimezoneDB Timezones API
  slug: timezonedb-timezones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timezonedb/openapi/timezonedb-timezones-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: timezonedb.com
  mta_sts: true
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - amazon-ses
  - google
hosts:
- cert_expires: Feb 14 22:03:34 2027 GMT
  host: timezonedb.com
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
- cert_expires: Feb 14 22:03:34 2027 GMT
  host: api.timezonedb.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TimezoneDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TimezoneDB, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: TimezoneDB
provider_slug: timezonedb
slug: timezonedb-domain-security
source_filename: timezonedb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: timezonedb.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 22:03:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.timezonedb.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 22:03:34 2027 GMT\n  hsts: null\ndomains:\n- domain: timezonedb.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/timezonedb/security/timezonedb-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Timezone
- Time
- Geographic Coordinates
- DST
- UTC Offset
- Time Conversion
- Location
---
