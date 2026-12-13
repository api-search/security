---
api_specs:
- filename: rusender-ru-default-api-openapi.yml
  format: yaml
  label: RuSender Аккаунт API
  slug: rusender-ru-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rusender-ru/openapi/rusender-ru-default-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: rusender.ru
  spf: true
hosts:
- cert_expires: Jan 31 06:47:38 2027 GMT
  host: rusender.ru
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RuSender Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RuSender, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: RuSender
provider_slug: rusender-ru
slug: rusender-ru-domain-security
source_filename: rusender-ru-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rusender.ru\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 06:47:38 2027 GMT\n  hsts: false\ndomains:\n- domain: rusender.ru\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rusender-ru/security/rusender-ru-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Email Marketing
- Russian
- Software-as-a-Service
- Marketing Automation
---
