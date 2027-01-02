---
api_specs:
- filename: decionis-com-well-known-openapi.json
  format: json
  label: Decionis Policy Evaluation API .well-known API
  slug: decionis-policy-evaluation-api-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decionis-com/openapi/_original/decionis-com-well-known-openapi.json
- filename: decionis-com-openapi-openapi.yml
  format: yaml
  label: Decionis Vertex Extension Verify API Openapi API
  slug: decionis-vertex-extension-verify-api-openapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decionis-com/openapi/_original/decionis-com-openapi-openapi.yml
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
  domain: decionis.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 20 21:39:23 2027 GMT
  host: decionis.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 21:37:23 2027 GMT
  host: commerce.decionis.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 21:39:23 2027 GMT
  host: api.decionis.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: decionis-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for decionis-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: decionis-com
provider_slug: decionis-com
slug: decionis-com-domain-security
source_filename: decionis-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: decionis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 21:39:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: commerce.decionis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 21:37:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.decionis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 21:39:23 2027 GMT\n  hsts: null\ndomains:\n- domain: decionis.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/decionis-com/security/decionis-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Decision-Making
- Enterprise
- Automation
- Finance
---
