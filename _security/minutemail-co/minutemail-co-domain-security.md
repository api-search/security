---
api_specs:
- filename: minutemail-co-openapi-generated.yml
  format: yaml
  label: MinuteMail API
  slug: minutemail-co-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minutemail-co/openapi/_ae-authored/minutemail-co-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: minutemail.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 17 11:36:34 2027 GMT
  host: minutemail.co
  hsts: false
  https: true
  https_record:
    alpn:
    - h3,h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 17 10:53:19 2027 GMT
  host: docs.minutemail.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 10:53:11 2027 GMT
  host: api.minutemail.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MinuteMail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MinuteMail, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: MinuteMail
provider_slug: minutemail-co
slug: minutemail-co-domain-security
source_filename: minutemail-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: minutemail.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3,h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 11:36:34 2027 GMT\n  hsts: false\n- host: docs.minutemail.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 10:53:19 2027 GMT\n  hsts: false\n- host: api.minutemail.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 10:53:11 2027 GMT\n  hsts: null\ndomains:\n- domain: minutemail.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/minutemail-co/security/minutemail-co-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Email Testing
- Auth Testing
- Mock OAuth
- REST API
- SDK
- MCP Server
- Ephemeral Mailboxes
---
