---
api_specs:
- filename: saylorinnovations-com-api-openapi.json
  format: json
  label: Saylor Innovations Agent API API
  slug: saylor-innovations-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saylorinnovations-com/openapi/_original/saylorinnovations-com-api-openapi.json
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
  domain: saylorinnovations.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 15:44:48 2027 GMT
  host: saylorinnovations.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 15 03:18:15 2027 GMT
  host: bazaar.saylorinnovations.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: x402.saylorinnovations.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''x402.saylor'
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: saylorinnovations-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for saylorinnovations-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: saylorinnovations-com
provider_slug: saylorinnovations-com
slug: saylorinnovations-com-domain-security
source_filename: saylorinnovations-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: saylorinnovations.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 15:44:48 2027 GMT\n  hsts: null\n- host: bazaar.saylorinnovations.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 03:18:15 2027 GMT\n  hsts: null\n- host: x402.saylorinnovations.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''x402.saylor'\n  hsts: null\ndomains:\n- domain: saylorinnovations.com\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/saylorinnovations-com/security/saylorinnovations-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Web Development
- Automation
- AI Integration
- Small Business
- Digital Services
---
