---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: true
  domain: envoyglobal.com
  spf: true
hosts:
- cert_expires: Feb  5 07:45:31 2027 GMT
  host: www.envoyglobal.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Envoy Global Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Envoy Global, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Envoy Global
provider_slug: envoy-global
slug: envoy-global-domain-security
source_filename: envoy-global-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.envoyglobal.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 07:45:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: envoyglobal.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/envoy-global/security/envoy-global-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Immigration
- Software-as-a-Service
- Global Talent
- Workforce
---
