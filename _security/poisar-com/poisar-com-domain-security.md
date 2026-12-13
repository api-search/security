---
api_specs:
- filename: poisar-com-customer-intelligence-api-openapi.yml
  format: yaml
  label: Poisar Customer intelligence API
  slug: poisar-com-customer-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poisar-com/openapi/poisar-com-customer-intelligence-api-openapi.yml
- filename: poisar-com-public-discovery-api-openapi.yml
  format: yaml
  label: Poisar Public discovery API
  slug: poisar-com-public-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poisar-com/openapi/poisar-com-public-discovery-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: true
  domain: poisar.com
  spf: true
hosts:
- cert_expires: Dec 27 13:34:23 2026 GMT
  host: poisar.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Poisar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Poisar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Poisar
provider_slug: poisar-com
slug: poisar-com-domain-security
source_filename: poisar-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: poisar.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 27 13:34:23 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: poisar.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/poisar-com/security/poisar-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Finance
- Market Data
- Research
- Trading
- Cryptocurrency
---
