---
api_specs:
- filename: socialhive-pro-openapi-generated.yml
  format: yaml
  label: SocialHive Pro API
  slug: socialhive-pro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialhive-pro/openapi/_ae-authored/socialhive-pro-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: socialhive.pro
  spf: true
hosts:
- cert_expires: Jan 26 09:25:37 2027 GMT
  host: socialhive.pro
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SocialHive Pro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SocialHive Pro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SocialHive Pro
provider_slug: socialhive-pro
slug: socialhive-pro-domain-security
source_filename: socialhive-pro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: socialhive.pro\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 09:25:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: socialhive.pro\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/socialhive-pro/security/socialhive-pro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
