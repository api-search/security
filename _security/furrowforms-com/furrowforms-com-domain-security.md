---
api_specs:
- filename: furrowforms-com-openapi-generated.yml
  format: yaml
  label: Furrow Forms API
  slug: furrowforms-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/furrowforms-com/openapi/_ae-authored/furrowforms-com-openapi-generated.yml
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
  domain: furrowforms.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 22 15:28:13 2027 GMT
  host: furrowforms.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 22:39:15 2027 GMT
  host: api.furrowforms.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Furrow Forms Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Furrow Forms, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Furrow Forms
provider_slug: furrowforms-com
slug: furrowforms-com-domain-security
source_filename: furrowforms-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: furrowforms.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 15:28:13 2027 GMT\n  hsts: false\n- host: api.furrowforms.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 22:39:15 2027 GMT\n  hsts: null\ndomains:\n- domain: furrowforms.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/furrowforms-com/security/furrowforms-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Forms
- Backend
- Artificial Intelligence
- Integration
---
