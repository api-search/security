---
api_specs:
- filename: ppc-io-openapi-generated.yml
  format: yaml
  label: PPC.io API
  slug: ppc-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ppc-io/openapi/_ae-authored/ppc-io-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: true
  domain: ppc.io
  spf: true
hosts:
- cert_expires: Feb  1 14:58:52 2027 GMT
  host: ppc.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PPC.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PPC.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: PPC.io
provider_slug: ppc-io
slug: ppc-io-domain-security
source_filename: ppc-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ppc.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 14:58:52 2027 GMT\n  hsts: false\ndomains:\n- domain: ppc.io\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ppc-io/security/ppc-io-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Artificial Intelligence
- PPC
- Landing Page Builder
- Agency Services
- Google Ads
---
