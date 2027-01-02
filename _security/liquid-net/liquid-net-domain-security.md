---
api_specs:
- filename: liquid-net-openapi-generated.yml
  format: yaml
  label: Liquid Network API
  slug: liquid-net-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquid-net/openapi/_ae-authored/liquid-net-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: liquid.net
  spf: true
hosts:
- cert_expires: Jan 19 23:31:17 2027 GMT
  host: liquid.net
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Liquid Network Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Liquid Network, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Liquid Network
provider_slug: liquid-net
slug: liquid-net-domain-security
source_filename: liquid-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: liquid.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 23:31:17 2027 GMT\n  hsts: false\ndomains:\n- domain: liquid.net\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/liquid-net/security/liquid-net-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Bitcoin
- Capital Markets
- Infrastructure
- Developers
- Merchants
---
