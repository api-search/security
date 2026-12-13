---
api_specs:
- filename: xenition-com-openapi-generated.yml
  format: yaml
  label: Xenition API
  slug: xenition-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xenition-com/openapi/_ae-authored/xenition-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: xenition.com
  spf: true
hosts:
- cert_expires: Jan  6 07:05:16 2027 GMT
  host: xenition.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Xenition Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xenition, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Xenition
provider_slug: xenition-com
slug: xenition-com-domain-security
source_filename: xenition-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xenition.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 07:05:16 2027 GMT\n  hsts: false\ndomains:\n- domain: xenition.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xenition-com/security/xenition-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Workspace
- Collaboration
- Automation
- Productivity
---
