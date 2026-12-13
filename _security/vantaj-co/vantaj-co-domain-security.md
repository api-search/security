---
api_specs:
- filename: vantaj-co-openapi-generated.yml
  format: yaml
  label: Vantaj API
  slug: vantaj-co-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vantaj-co/openapi/_ae-authored/vantaj-co-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: vantaj.co
  spf: true
hosts:
- cert_expires: Jan 31 13:09:01 2027 GMT
  host: vantaj.co
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vantaj Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vantaj, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Vantaj
provider_slug: vantaj-co
slug: vantaj-co-domain-security
source_filename: vantaj-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vantaj.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 13:09:01 2027 GMT\n  hsts: false\ndomains:\n- domain: vantaj.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vantaj-co/security/vantaj-co-domain-security.yml
summary_line: TLSv1.3
tags:
- Monitoring
- Uptime
- Status Pages
- Alerts
---
