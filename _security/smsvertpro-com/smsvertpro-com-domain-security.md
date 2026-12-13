---
api_specs:
- filename: smsvertpro-com-openapi.yml
  format: yaml
  label: SMS Vert Pro API
  slug: sms-vert-pro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smsvertpro-com/openapi/smsvertpro-com-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: smsvertpro.com
  spf: true
hosts:
- cert_expires: Jan 24 01:06:18 2027 GMT
  host: www.smsvertpro.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SMS Vert Pro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SMS Vert Pro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SMS Vert Pro
provider_slug: smsvertpro-com
slug: smsvertpro-com-domain-security
source_filename: smsvertpro-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.smsvertpro.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 01:06:18 2027 GMT\n  hsts: false\ndomains:\n- domain: smsvertpro.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smsvertpro-com/security/smsvertpro-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- SMS
- Marketing
- Messaging
- France
- MCP
- OTP
- RCS
- Transactional Messaging
---
