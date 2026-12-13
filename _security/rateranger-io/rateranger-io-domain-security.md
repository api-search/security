---
api_specs:
- filename: rateranger-io-agent-api-openapi.yml
  format: yaml
  label: Rate Ranger Agent API
  slug: rateranger-io-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rateranger-io/openapi/rateranger-io-agent-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: rateranger.io
  spf: true
hosts:
- cert_expires: Mar  9 23:59:59 2027 GMT
  host: rateranger.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rate Ranger Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rate Ranger, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Rate Ranger
provider_slug: rateranger-io
slug: rateranger-io-domain-security
source_filename: rateranger-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rateranger.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: rateranger.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rateranger-io/security/rateranger-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Hotels
- Price Monitoring
- Email Notifications
- Travel
---
