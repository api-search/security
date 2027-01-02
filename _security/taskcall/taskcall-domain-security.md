---
api_specs:
- filename: taskcall-components-api-openapi.yml
  format: yaml
  label: TaskCall Components API
  slug: taskcall-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskcall/openapi/taskcall-components-api-openapi.yml
- filename: taskcall-incidents-api-openapi.yml
  format: yaml
  label: TaskCall Incidents API
  slug: taskcall-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskcall/openapi/taskcall-incidents-api-openapi.yml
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
  domain: taskcallapp.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - zoom
hosts:
- cert_expires: Jan 31 02:13:04 2027 GMT
  host: taskcallapp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 02:13:04 2027 GMT
  host: docs.taskcallapp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 16:50:26 2027 GMT
  host: incidents-api.taskcallapp.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TaskCall Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TaskCall, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TaskCall
provider_slug: taskcall
slug: taskcall-domain-security
source_filename: taskcall-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: taskcallapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 02:13:04 2027 GMT\n  hsts: null\n- host: docs.taskcallapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 02:13:04 2027 GMT\n  hsts: null\n- host: incidents-api.taskcallapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 16:50:26 2027 GMT\n  hsts: null\ndomains:\n- domain: taskcallapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taskcall/security/taskcall-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Incident Management
- On-Call
- Alerting
- DevOps
- SRE
- ITSM
---
