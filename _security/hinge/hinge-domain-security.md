---
api_specs:
- filename: hinge-openapi-generated.yml
  format: yaml
  label: Hinge API
  slug: hinge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hinge/openapi/_ae-authored/hinge-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: hinge.co
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: zendesk.com
  spf: true
hosts:
- cert_expires: Feb 22 01:10:32 2027 GMT
  host: hinge.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 23 17:59:55 2027 GMT
  host: developer.zendesk.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Hinge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hinge, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Hinge
provider_slug: hinge
slug: hinge-domain-security
source_filename: hinge-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hinge.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 01:10:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.zendesk.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 17:59:55 2027 GMT\n  hsts: false\ndomains:\n- domain: hinge.co\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n- domain: zendesk.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hinge/security/hinge-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Dating
- Relationships
- Consumer App
- Mobile
- Match Group
- Social
---
