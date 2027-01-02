---
api_specs:
- filename: mailtester-com-agent-gateway-api-openapi.yml
  format: yaml
  label: MailTester Agent Gateway API
  slug: mailtester-com-agent-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailtester-com/openapi/mailtester-com-agent-gateway-api-openapi.yml
- filename: mailtester-com-credits-api-openapi.yml
  format: yaml
  label: MailTester Credits API
  slug: mailtester-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailtester-com/openapi/mailtester-com-credits-api-openapi.yml
- filename: mailtester-com-verify-api-openapi.yml
  format: yaml
  label: MailTester Verify API
  slug: mailtester-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailtester-com/openapi/mailtester-com-verify-api-openapi.yml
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
  domain: mailtester.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 03:14:49 2027 GMT
  host: mailtester.com
  hsts: false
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
- cert_expires: Feb 11 03:14:49 2027 GMT
  host: app.mailtester.com
  hsts: false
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MailTester Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MailTester, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: MailTester
provider_slug: mailtester-com
slug: mailtester-com-domain-security
source_filename: mailtester-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mailtester.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 03:14:49 2027 GMT\n  hsts: false\n- host: app.mailtester.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 03:14:49 2027 GMT\n  hsts: false\ndomains:\n- domain: mailtester.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mailtester-com/security/mailtester-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Email Verification
- Deliverability Testing
- List Cleaning
- Marketing Tools
---
