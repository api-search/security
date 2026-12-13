---
api_specs:
- filename: plainfreight-com-offer-api-openapi.yml
  format: yaml
  label: Plain Freight Offer API
  slug: plainfreight-com-offer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plainfreight-com/openapi/plainfreight-com-offer-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: plainfreight.com
  spf: true
hosts:
- cert_expires: Jan 21 09:31:34 2027 GMT
  host: plainfreight.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Plain Freight Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Plain Freight, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Plain Freight
provider_slug: plainfreight-com
slug: plainfreight-com-domain-security
source_filename: plainfreight-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: plainfreight.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 09:31:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: plainfreight.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plainfreight-com/security/plainfreight-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Freight
- Logistics
- Shipping
- China
- USA
---
