---
api_specs:
- filename: usanaru-com-openapi-generated.yml
  format: yaml
  label: USAnaru API
  slug: usanaru-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usanaru-com/openapi/_ae-authored/usanaru-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: usanaru.com
  spf: false
hosts:
- cert_expires: Jan  8 01:29:33 2027 GMT
  host: usanaru.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: USAnaru Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for USAnaru, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: USAnaru
provider_slug: usanaru-com
slug: usanaru-com-domain-security
source_filename: usanaru-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usanaru.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 01:29:33 2027 GMT\n  hsts: null\ndomains:\n- domain: usanaru.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usanaru-com/security/usanaru-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Education
- International Students
- Boarding Schools
- Data Platform
---
