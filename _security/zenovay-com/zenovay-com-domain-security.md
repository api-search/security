---
api_specs:
- filename: zenovay-com-openapi-generated.yml
  format: yaml
  label: Zenovay API
  slug: zenovay-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenovay-com/openapi/_ae-authored/zenovay-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-11-29'
    index:
    - alpn:
      - h2
      target: zenovay.com
    published: true
  dnssec: true
  domain: zenovay.com
  spf: true
hosts:
- cert_expires: Jan 27 14:46:10 2027 GMT
  host: zenovay.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zenovay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zenovay, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Zenovay
provider_slug: zenovay-com
slug: zenovay-com-domain-security
source_filename: zenovay-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zenovay.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 14:46:10 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: zenovay.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-29'\n    published: true\n    index:\n    - target: zenovay.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/zenovay-com/security/zenovay-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Analytics
- Software-as-a-Service
- Revenue
- Startups
- Marketing
---
