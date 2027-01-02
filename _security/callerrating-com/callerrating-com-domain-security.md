---
api_specs:
- filename: callerrating-com-feed-api-openapi.yml
  format: yaml
  label: CallerRating Feed API
  slug: callerrating-com-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callerrating-com/openapi/callerrating-com-feed-api-openapi.yml
- filename: callerrating-com-numbers-api-openapi.yml
  format: yaml
  label: CallerRating Numbers API
  slug: callerrating-com-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callerrating-com/openapi/callerrating-com-numbers-api-openapi.yml
- filename: callerrating-com-places-api-openapi.yml
  format: yaml
  label: CallerRating Places API
  slug: callerrating-com-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callerrating-com/openapi/callerrating-com-places-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: callerrating.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 12 17:32:19 2027 GMT
  host: callerrating.com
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
name: CallerRating Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CallerRating, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: CallerRating
provider_slug: callerrating-com
slug: callerrating-com-domain-security
source_filename: callerrating-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: callerrating.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 17:32:19 2027 GMT\n  hsts: false\ndomains:\n- domain: callerrating.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/callerrating-com/security/callerrating-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Phone Numbers
- Caller ID
- Spam Detection
- Reviews
- Telecommunications
- MCP
- A2A
- Open Data
---
