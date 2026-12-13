---
api_specs:
- filename: transipal-com-openapi-generated.yml
  format: yaml
  label: Transipal API
  slug: transipal-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transipal-com/openapi/_ae-authored/transipal-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: true
  domain: transipal.com
  spf: true
hosts:
- cert_expires: Feb 19 03:22:38 2027 GMT
  host: transipal.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Transipal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Transipal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Transipal
provider_slug: transipal-com
slug: transipal-com-domain-security
source_filename: transipal-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: transipal.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 03:22:38 2027 GMT\n  hsts: false\ndomains:\n- domain: transipal.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/transipal-com/security/transipal-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Warehouse
- Software-as-a-Service
- Logistics
- Inventory
---
