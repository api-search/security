---
api_specs:
- filename: rsnc-network-events-api-openapi.yml
  format: yaml
  label: Resonance Events API
  slug: rsnc-network-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rsnc-network/openapi/rsnc-network-events-api-openapi.yml
- filename: rsnc-network-gas-relayer-api-openapi.yml
  format: yaml
  label: Resonance Gas Relayer API
  slug: rsnc-network-gas-relayer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rsnc-network/openapi/rsnc-network-gas-relayer-api-openapi.yml
- filename: rsnc-network-health-api-openapi.yml
  format: yaml
  label: Resonance Health API
  slug: rsnc-network-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rsnc-network/openapi/rsnc-network-health-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: rsnc.network
  spf: true
hosts:
- cert_expires: Jan 10 05:38:49 2027 GMT
  host: rsnc.network
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Resonance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Resonance, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Resonance
provider_slug: rsnc-network
slug: rsnc-network-domain-security
source_filename: rsnc-network-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rsnc.network\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 05:38:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rsnc.network\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rsnc-network/security/rsnc-network-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- LiveOps
- Avatars
- Blockchain
---
