---
api_specs:
- filename: gaianet-openapi-generated.yml
  format: yaml
  label: Gaia API
  slug: gaianet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gaianet/openapi/_ae-authored/gaianet-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: gaianet.ai
  spf: true
hosts:
- cert_expires: Feb 28 01:30:08 2027 GMT
  host: www.gaianet.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Gaia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gaia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Gaia
provider_slug: gaianet
slug: gaianet-domain-security
source_filename: gaianet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gaianet.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 01:30:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: gaianet.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gaianet/security/gaianet-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Decentralized AI
- Open Source
- Privacy
- Security
---
