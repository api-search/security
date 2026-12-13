---
api_specs:
- filename: signetsentry-com-openapi-openapi.json
  format: json
  label: Signet Sentry API Openapi API
  slug: signet-sentry-api-openapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signetsentry-com/openapi/_original/signetsentry-com-openapi-openapi.json
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: signetsentry.com
  spf: true
hosts:
- cert_expires: Feb 18 00:51:14 2027 GMT
  host: signetsentry.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Signet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Signet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Signet
provider_slug: signetsentry-com
slug: signetsentry-com-domain-security
source_filename: signetsentry-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: signetsentry.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 00:51:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: signetsentry.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signetsentry-com/security/signetsentry-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Fraud Prevention
- Identity Verification
- Device Intelligence
- Payments
---
