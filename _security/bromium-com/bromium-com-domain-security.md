---
api_specs:
- filename: bromium-com-openapi-generated.yml
  format: yaml
  label: Bromium API
  slug: bromium-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bromium-com/openapi/_ae-authored/bromium-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: bromium.com
  spf: true
hosts:
- cert_expires: Jan 13 17:50:49 2027 GMT
  host: bromium.com
  hsts: true
  hsts_max_age: 600
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bromium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bromium, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bromium
provider_slug: bromium-com
slug: bromium-com-domain-security
source_filename: bromium-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bromium.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 17:50:49 2027 GMT\n  hsts: true\n  hsts_max_age: 600\ndomains:\n- domain: bromium.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bromium-com/security/bromium-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Endpoint Security
- Cyber Resilience
- Threat Containment
- Device Management
- Printer Security
- Enterprise Software
---
