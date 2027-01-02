---
api_specs:
- filename: nirvanahq-com-analytics-api-openapi.yml
  format: yaml
  label: Nirvana Analytics API
  slug: nirvanahq-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nirvanahq-com/openapi/nirvanahq-com-analytics-api-openapi.yml
- filename: nirvanahq-com-counts-api-openapi.yml
  format: yaml
  label: Nirvana Counts API
  slug: nirvanahq-com-counts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nirvanahq-com/openapi/nirvanahq-com-counts-api-openapi.yml
- filename: nirvanahq-com-tags-api-openapi.yml
  format: yaml
  label: Nirvana Tags API
  slug: nirvanahq-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nirvanahq-com/openapi/nirvanahq-com-tags-api-openapi.yml
- filename: nirvanahq-com-tasks-api-openapi.yml
  format: yaml
  label: Nirvana Tasks API
  slug: nirvanahq-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nirvanahq-com/openapi/nirvanahq-com-tasks-api-openapi.yml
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
  domain: nirvanahq.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 06:07:48 2027 GMT
  host: nirvanahq.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 05:26:06 2027 GMT
  host: api.nirvanahq.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nirvana Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nirvana, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nirvana
provider_slug: nirvanahq-com
slug: nirvanahq-com-domain-security
source_filename: nirvanahq-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nirvanahq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 06:07:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.nirvanahq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 05:26:06 2027 GMT\n  hsts: false\ndomains:\n- domain: nirvanahq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nirvanahq-com/security/nirvanahq-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- To-Do
- Productivity
- Task Management
- Collaboration
- Cross-Platform
---
