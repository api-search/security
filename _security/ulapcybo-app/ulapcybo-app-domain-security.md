---
api_specs:
- filename: ulapcybo-app-openapi-generated.yml
  format: yaml
  label: CYBO API
  slug: ulapcybo-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ulapcybo-app/openapi/_ae-authored/ulapcybo-app-openapi-generated.yml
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
  domain: ulapcybo.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 18 03:11:09 2027 GMT
  host: ulapcybo.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 16:32:38 2027 GMT
  host: docs.ulapcybo.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: attest.ulapcybo.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CYBO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CYBO, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: CYBO
provider_slug: ulapcybo-app
slug: ulapcybo-app-domain-security
source_filename: ulapcybo-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ulapcybo.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 03:11:09 2027 GMT\n  hsts: false\n- host: docs.ulapcybo.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 16:32:38 2027 GMT\n  hsts: false\n- host: attest.ulapcybo.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: ulapcybo.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ulapcybo-app/security/ulapcybo-app-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Cybersecurity
- Explainable AI
- TrustworthyAI
- Platform
---
