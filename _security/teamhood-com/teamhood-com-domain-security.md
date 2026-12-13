---
api_specs:
- filename: teamhood-com-openapi-generated.yml
  format: yaml
  label: Teamhood API
  slug: teamhood-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teamhood-com/openapi/_ae-authored/teamhood-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: teamhood.com
  spf: true
hosts:
- cert_expires: Feb  3 12:19:45 2027 GMT
  host: teamhood.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Teamhood Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Teamhood, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Teamhood
provider_slug: teamhood-com
slug: teamhood-com-domain-security
source_filename: teamhood-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: teamhood.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 12:19:45 2027 GMT\n  hsts: false\ndomains:\n- domain: teamhood.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/teamhood-com/security/teamhood-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Project Management
- Engineering
- Architecture
- Resource Planning
---
