---
api_specs:
- filename: pdfia-com-openapi-generated.yml
  format: yaml
  label: pdfia API
  slug: pdfia-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfia-com/openapi/_ae-authored/pdfia-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: pdfia.com
  spf: true
hosts:
- cert_expires: Jan 18 23:30:02 2027 GMT
  host: pdfia.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: pdfia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for pdfia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: pdfia
provider_slug: pdfia-com
slug: pdfia-com-domain-security
source_filename: pdfia-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pdfia.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 23:30:02 2027 GMT\n  hsts: false\ndomains:\n- domain: pdfia.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pdfia-com/security/pdfia-com-domain-security.yml
summary_line: TLSv1.3
tags:
- PDF
- Tools
- Privacy
- Free
- Browser
---
