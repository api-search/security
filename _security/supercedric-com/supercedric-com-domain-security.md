---
api_specs:
- filename: supercedric-com-openapi-generated.yml
  format: yaml
  label: Supercedric API
  slug: supercedric-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercedric-com/openapi/_ae-authored/supercedric-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: supercedric.com
  spf: true
hosts:
- cert_expires: Feb 17 19:29:21 2027 GMT
  host: supercedric.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Supercedric Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Supercedric, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Supercedric
provider_slug: supercedric-com
slug: supercedric-com-domain-security
source_filename: supercedric-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: supercedric.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 19:29:21 2027 GMT\n  hsts: false\ndomains:\n- domain: supercedric.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/supercedric-com/security/supercedric-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Onboarding
- Live-Agent
- Software Adoption
- Enterprise
---
