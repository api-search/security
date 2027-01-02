---
api_specs:
- filename: ballerine-signal-api-openapi.json
  format: json
  label: Ballerine Signal API Signal-api API
  slug: ballerine-signal-api-signal-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ballerine/openapi/_original/ballerine-signal-api-openapi.json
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
  domain: ballerine.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 02:15:21 2027 GMT
  host: ballerine.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 22 00:29:39 2027 GMT
  host: docs.ballerine.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.ballerine.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ballerine Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ballerine, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ballerine
provider_slug: ballerine
slug: ballerine-domain-security
source_filename: ballerine-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ballerine.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 02:15:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.ballerine.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 00:29:39 2027 GMT\n  hsts: false\n- host: api.ballerine.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: ballerine.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ballerine/security/ballerine-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Merchant Risk
- Compliance
- Fintech
---
