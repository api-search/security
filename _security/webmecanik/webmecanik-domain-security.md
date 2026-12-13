---
api_specs:
- filename: webmecanik-openapi-generated.yml
  format: yaml
  label: Webmecanik Automation API
  slug: webmecanik-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webmecanik/openapi/_ae-authored/webmecanik-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: webmecanik.com
  spf: true
hosts:
- cert_expires: Jan 29 23:50:00 2027 GMT
  host: webmecanik.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Webmecanik Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Webmecanik, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Webmecanik
provider_slug: webmecanik
slug: webmecanik-domain-security
source_filename: webmecanik-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: webmecanik.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 29 23:50:00 2027 GMT\n  hsts: false\ndomains:\n- domain: webmecanik.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/webmecanik/security/webmecanik-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Marketing Automation
- CRM
- Email Marketing
- Lead Management
- Webhook
- OAuth
---
