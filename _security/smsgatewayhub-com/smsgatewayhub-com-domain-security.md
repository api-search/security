---
api_specs:
- filename: smsgatewayhub-com-openapi-generated.yml
  format: yaml
  label: SMSGatewayHub API
  slug: smsgatewayhub-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsgatewayhub-com/openapi/_ae-authored/smsgatewayhub-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: smsgatewayhub.com
  spf: true
hosts:
- cert_expires: May 19 09:38:55 2027 GMT
  host: www.smsgatewayhub.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SMSGatewayHub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SMSGatewayHub, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SMSGatewayHub
provider_slug: smsgatewayhub-com
slug: smsgatewayhub-com-domain-security
source_filename: smsgatewayhub-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.smsgatewayhub.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 19 09:38:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: smsgatewayhub.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smsgatewayhub-com/security/smsgatewayhub-com-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- SMS
- Messaging
- Cloud
---
