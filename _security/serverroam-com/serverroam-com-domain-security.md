---
api_specs:
- filename: serverroam-com-openapi-generated.yml
  format: yaml
  label: ServerRoam API
  slug: serverroam-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serverroam-com/openapi/_ae-authored/serverroam-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: serverroam.com
  spf: true
hosts:
- cert_expires: Feb 17 12:23:00 2027 GMT
  host: serverroam.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ServerRoam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ServerRoam, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ServerRoam
provider_slug: serverroam-com
slug: serverroam-com-domain-security
source_filename: serverroam-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: serverroam.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 12:23:00 2027 GMT\n  hsts: false\ndomains:\n- domain: serverroam.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/serverroam-com/security/serverroam-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Gaming
- Multiplayer
- Server List
---
