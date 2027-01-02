---
api_specs:
- filename: remem-me-access-api-openapi.yml
  format: yaml
  label: remem-me Access API
  slug: remem-me-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remem-me/openapi/remem-me-access-api-openapi.yml
- filename: remem-me-collections-api-openapi.yml
  format: yaml
  label: remem-me Collections API
  slug: remem-me-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remem-me/openapi/remem-me-collections-api-openapi.yml
- filename: remem-me-replication-api-openapi.yml
  format: yaml
  label: remem-me Replication API
  slug: remem-me-replication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remem-me/openapi/remem-me-replication-api-openapi.yml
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
  domain: remem.me
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 08:00:47 2027 GMT
  host: remem.me
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 07:03:26 2027 GMT
  host: rpl.remem.me
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: remem-me Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for remem-me, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: remem-me
provider_slug: remem-me
slug: remem-me-domain-security
source_filename: remem-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: remem.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 08:00:47 2027 GMT\n  hsts: false\n- host: rpl.remem.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 07:03:26 2027 GMT\n  hsts: null\ndomains:\n- domain: remem.me\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/remem-me/security/remem-me-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Bible
- Memory
- Non-Profit
- Education
- Mobile App
- Open Source
---
