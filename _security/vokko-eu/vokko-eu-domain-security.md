---
api_specs:
- filename: vokko-eu-api-keys-api-openapi.yml
  format: yaml
  label: Vokko Api Keys API
  slug: vokko-eu-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vokko-eu/openapi/vokko-eu-api-keys-api-openapi.yml
- filename: vokko-eu-hosts-api-openapi.yml
  format: yaml
  label: Vokko Hosts API
  slug: vokko-eu-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vokko-eu/openapi/vokko-eu-hosts-api-openapi.yml
- filename: vokko-eu-paid-api-openapi.yml
  format: yaml
  label: Vokko Paid API
  slug: vokko-eu-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vokko-eu/openapi/vokko-eu-paid-api-openapi.yml
- filename: vokko-eu-well-known-api-openapi.yml
  format: yaml
  label: Vokko .well Known API
  slug: vokko-eu-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vokko-eu/openapi/vokko-eu-well-known-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: vokko.eu
  spf: true
hosts:
- cert_expires: Jan 25 13:32:45 2027 GMT
  host: vokko.eu
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vokko Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vokko, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Vokko
provider_slug: vokko-eu
slug: vokko-eu-domain-security
source_filename: vokko-eu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vokko.eu\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 13:32:45 2027 GMT\n  hsts: false\ndomains:\n- domain: vokko.eu\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vokko-eu/security/vokko-eu-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Agents
- Commerce
- Multi-Protocol
- Index
---
