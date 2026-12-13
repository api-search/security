---
api_specs:
- filename: postflow-app-openapi-generated.yml
  format: yaml
  label: PostFlow API
  slug: postflow-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postflow-app/openapi/_ae-authored/postflow-app-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: postflow.app
  spf: true
hosts:
- cert_expires: Jan  7 01:02:49 2027 GMT
  host: postflow.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PostFlow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PostFlow, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PostFlow
provider_slug: postflow-app
slug: postflow-app-domain-security
source_filename: postflow-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: postflow.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  7 01:02:49 2027 GMT\n  hsts: false\ndomains:\n- domain: postflow.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/postflow-app/security/postflow-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Content Scheduling
- Content Planning
- Collaboration
- Approvals
- Analytics
---
