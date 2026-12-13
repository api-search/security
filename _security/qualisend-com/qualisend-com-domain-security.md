---
api_specs:
- filename: qualisend-com-account-api-openapi.yml
  format: yaml
  label: Qualisend Account API
  slug: qualisend-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualisend-com/openapi/qualisend-com-account-api-openapi.yml
- filename: qualisend-com-jobs-api-openapi.yml
  format: yaml
  label: Qualisend Jobs API
  slug: qualisend-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualisend-com/openapi/qualisend-com-jobs-api-openapi.yml
- filename: qualisend-com-verification-api-openapi.yml
  format: yaml
  label: Qualisend Verification API
  slug: qualisend-com-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualisend-com/openapi/qualisend-com-verification-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: qualisend.com
  spf: true
hosts:
- cert_expires: Dec 19 19:32:44 2026 GMT
  host: qualisend.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Qualisend Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qualisend, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Qualisend
provider_slug: qualisend-com
slug: qualisend-com-domain-security
source_filename: qualisend-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qualisend.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 19 19:32:44 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: qualisend.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qualisend-com/security/qualisend-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email Verification
- Marketing
- Software-as-a-Service
- Tools
---
