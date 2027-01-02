---
api_specs:
- filename: trymnemo-com-namespace-api-openapi.yml
  format: yaml
  label: Mnemo Protocol Namespace API
  slug: trymnemo-com-namespace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymnemo-com/openapi/trymnemo-com-namespace-api-openapi.yml
- filename: trymnemo-com-objects-api-openapi.yml
  format: yaml
  label: Mnemo Protocol Objects API
  slug: trymnemo-com-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymnemo-com/openapi/trymnemo-com-objects-api-openapi.yml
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
  domain: trymnemo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 20:25:58 2027 GMT
  host: www.trymnemo.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 22:10:35 2027 GMT
  host: api.trymnemo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Mnemo Protocol Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mnemo Protocol, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Mnemo Protocol
provider_slug: trymnemo-com
slug: trymnemo-com-domain-security
source_filename: trymnemo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trymnemo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 20:25:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.trymnemo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 22:10:35 2027 GMT\n  hsts: null\ndomains:\n- domain: trymnemo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trymnemo-com/security/trymnemo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Embeddings
- Verification
- Vector Provenance
- Payments
---
