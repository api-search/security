---
api_specs:
- filename: urbot-net-openapi-generated.yml
  format: yaml
  label: URBot API
  slug: urbot-net-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urbot-net/openapi/_ae-authored/urbot-net-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: urbot.net
  spf: true
hosts:
- cert_expires: Jan 18 15:09:46 2027 GMT
  host: urbot.net
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: URBot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for URBot, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: URBot
provider_slug: urbot-net
slug: urbot-net-domain-security
source_filename: urbot-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: urbot.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 15:09:46 2027 GMT\n  hsts: false\ndomains:\n- domain: urbot.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/urbot-net/security/urbot-net-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Marketplace
- Privacy
- Bots
- Low Cost
---
