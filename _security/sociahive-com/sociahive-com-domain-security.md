---
api_specs:
- filename: sociahive-com-openapi-generated.yml
  format: yaml
  label: SociaHive API
  slug: sociahive-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sociahive-com/openapi/_ae-authored/sociahive-com-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: sociahive.com
  spf: true
hosts:
- cert_expires: Feb 11 08:36:34 2027 GMT
  host: sociahive.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SociaHive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SociaHive, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SociaHive
provider_slug: sociahive-com
slug: sociahive-com-domain-security
source_filename: sociahive-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sociahive.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 08:36:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sociahive.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sociahive-com/security/sociahive-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Social Media
- Automation
- Marketing
- Software-as-a-Service
---
