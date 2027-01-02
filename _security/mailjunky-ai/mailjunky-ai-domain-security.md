---
api_specs:
- filename: mailjunky-ai-analytics-api-openapi.yml
  format: yaml
  label: mailjunky-ai Analytics API
  slug: mailjunky-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailjunky-ai/openapi/mailjunky-ai-analytics-api-openapi.yml
- filename: mailjunky-ai-auth-api-openapi.yml
  format: yaml
  label: mailjunky-ai Auth API
  slug: mailjunky-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailjunky-ai/openapi/mailjunky-ai-auth-api-openapi.yml
- filename: mailjunky-ai-contacts-api-openapi.yml
  format: yaml
  label: mailjunky-ai Contacts API
  slug: mailjunky-ai-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailjunky-ai/openapi/mailjunky-ai-contacts-api-openapi.yml
- filename: mailjunky-ai-emails-api-openapi.yml
  format: yaml
  label: mailjunky-ai Emails API
  slug: mailjunky-ai-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailjunky-ai/openapi/mailjunky-ai-emails-api-openapi.yml
- filename: mailjunky-ai-events-api-openapi.yml
  format: yaml
  label: mailjunky-ai Events API
  slug: mailjunky-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailjunky-ai/openapi/mailjunky-ai-events-api-openapi.yml
- filename: mailjunky-ai-health-api-openapi.yml
  format: yaml
  label: mailjunky-ai Health API
  slug: mailjunky-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailjunky-ai/openapi/mailjunky-ai-health-api-openapi.yml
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
  domain: mailjunky.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 03:46:22 2027 GMT
  host: mailjunky.ai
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
- cert_expires: Feb 14 03:46:22 2027 GMT
  host: www.mailjunky.ai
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
name: mailjunky-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for mailjunky-ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: mailjunky-ai
provider_slug: mailjunky-ai
slug: mailjunky-ai-domain-security
source_filename: mailjunky-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mailjunky.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 03:46:22 2027 GMT\n  hsts: false\n- host: www.mailjunky.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 03:46:22 2027 GMT\n  hsts: false\ndomains:\n- domain: mailjunky.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mailjunky-ai/security/mailjunky-ai-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Email Marketing
- Artificial Intelligence
- Automation
- Analytics
---
