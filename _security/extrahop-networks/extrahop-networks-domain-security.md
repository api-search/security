---
api_specs:
- filename: extrahop-networks-openapi-generated.yml
  format: yaml
  label: ExtraHop Networks API
  slug: extrahop-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extrahop-networks/openapi/_ae-authored/extrahop-networks-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: true
  domain: extrahop.com
  spf: true
hosts:
- cert_expires: Feb 13 09:02:14 2027 GMT
  host: www.extrahop.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ExtraHop Networks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ExtraHop Networks, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: ExtraHop Networks
provider_slug: extrahop-networks
slug: extrahop-networks-domain-security
source_filename: extrahop-networks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.extrahop.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 09:02:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: extrahop.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/extrahop-networks/security/extrahop-networks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Network Security
- Real-Time Analytics
- AI-Driven
- Cloud
- Enterprise
---
