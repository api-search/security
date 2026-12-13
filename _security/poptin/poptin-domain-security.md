---
api_specs:
- filename: poptin-api-openapi.yml
  format: yaml
  label: Poptin REST API v1
  slug: poptin-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poptin/openapi/poptin-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: poptin.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: popt.in
  spf: true
hosts:
- cert_expires: Jan 28 16:25:43 2027 GMT
  host: poptin.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 25 09:06:25 2027 GMT
  host: developers.poptin.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan  6 21:08:51 2027 GMT
  host: api.popt.in
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Poptin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Poptin, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Poptin
provider_slug: poptin
slug: poptin-domain-security
source_filename: poptin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: poptin.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 16:25:43 2027 GMT\n  hsts: false\n- host: developers.poptin.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 09:06:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.popt.in\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 21:08:51 2027 GMT\n  hsts: null\ndomains:\n- domain: poptin.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n- domain: popt.in\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/poptin/security/poptin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketing
- Email Marketing
- Marketing Automation
- Lead Generation
- Conversion Optimization
- Forms
- Popups
- Contact Management
- Webhook
- E-Commerce
- Software-as-a-Service
---
