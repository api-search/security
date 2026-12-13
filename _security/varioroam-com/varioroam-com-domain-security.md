---
api_specs:
- filename: varioroam-com-openapi.json
  format: json
  label: varioroam eSIM configurator
  slug: varioroam-esim-configurator
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varioroam-com/openapi/varioroam-com-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: true
  domain: varioroam.com
  spf: true
hosts:
- cert_expires: Jan 13 08:42:43 2027 GMT
  host: varioroam.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: varioroam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for varioroam, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: varioroam
provider_slug: varioroam-com
slug: varioroam-com-domain-security
source_filename: varioroam-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: varioroam.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 08:42:43 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: varioroam.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/varioroam-com/security/varioroam-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Travel
- eSIM
- Prepaid
- Mobile Data
- International
---
