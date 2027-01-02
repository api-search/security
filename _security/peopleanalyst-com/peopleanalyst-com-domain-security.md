---
api_specs:
- filename: peopleanalyst-com-marketing-feeds-api-openapi.yml
  format: yaml
  label: PeopleAnalyst Marketing Feeds API
  slug: peopleanalyst-com-marketing-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peopleanalyst-com/openapi/peopleanalyst-com-marketing-feeds-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: peopleanalyst.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 05:02:17 2027 GMT
  host: peopleanalyst.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PeopleAnalyst Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PeopleAnalyst, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: PeopleAnalyst
provider_slug: peopleanalyst-com
slug: peopleanalyst-com-domain-security
source_filename: peopleanalyst-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: peopleanalyst.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 05:02:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: peopleanalyst.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/peopleanalyst-com/security/peopleanalyst-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- People Analytics
- Learning
- Reference
- Guides
- Tools
- HR metrics
- Community
---
