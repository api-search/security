---
api_specs:
- filename: second-front-openapi-generated.yml
  format: yaml
  label: Second Front API
  slug: second-front-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/second-front/openapi/_ae-authored/second-front-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: true
  domain: secondfront.com
  spf: true
hosts:
- cert_expires: Jan 28 13:45:24 2027 GMT
  host: www.secondfront.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Second Front Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Second Front, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Second Front
provider_slug: second-front
slug: second-front-domain-security
source_filename: second-front-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.secondfront.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 13:45:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: secondfront.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/second-front/security/second-front-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Consulting
- FedRAMP
- DoD
- Security
---
