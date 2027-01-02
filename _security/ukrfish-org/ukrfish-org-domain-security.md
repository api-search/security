---
api_specs:
- filename: ukrfish-org-api-openapi.json
  format: json
  label: ukrfish-ai Api API
  slug: ukrfish-ai-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukrfish-org/openapi/_original/ukrfish-org-api-openapi.json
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
  domain: ukrfish.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 00:43:27 2027 GMT
  host: ukrfish.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 23:56:13 2027 GMT
  host: dev.ukrfish.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 14:11:24 2027 GMT
  host: api.ukrfish.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: UKRFISH Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UKRFISH, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: UKRFISH
provider_slug: ukrfish-org
slug: ukrfish-org-domain-security
source_filename: ukrfish-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ukrfish.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 00:43:27 2027 GMT\n  hsts: false\n- host: dev.ukrfish.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 23:56:13 2027 GMT\n  hsts: false\n- host: api.ukrfish.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 14:11:24 2027 GMT\n  hsts: null\ndomains:\n- domain: ukrfish.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ukrfish-org/security/ukrfish-org-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Fishing
- Analytics
- Community
- Ukraine
- Water Resources
---
