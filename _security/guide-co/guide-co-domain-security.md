---
api_specs:
- filename: guide-co-openapi-generated.yml
  format: yaml
  label: Guide External API
  slug: guide-external-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guide-co/openapi/_ae-authored/guide-co-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: guide.co
  spf: true
hosts:
- cert_expires: Mar  8 09:31:10 2027 GMT
  host: www.guide.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 17 23:59:59 2027 GMT
  host: support.guide.co
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 28 18:39:04 2027 GMT
  host: app.guide.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Guide Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Guide, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Guide
provider_slug: guide-co
slug: guide-co-domain-security
source_filename: guide-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.guide.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 09:31:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: support.guide.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 23:59:59 2027 GMT\n  hsts: false\n- host: app.guide.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 18:39:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: guide.co\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/guide-co/security/guide-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Recruiting
- Interview Scheduling
- Artificial Intelligence
- Human Resources
- Candidate Experience
- Talent Acquisition
---
