---
api_specs:
- filename: supersaas-com-openapi-generated.yml
  format: yaml
  label: SuperSaaS API
  slug: supersaas-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supersaas-com/openapi/_ae-authored/supersaas-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: true
  domain: supersaas.com
  spf: true
hosts:
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: supersaas.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SuperSaaS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SuperSaaS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: SuperSaaS
provider_slug: supersaas-com
slug: supersaas-com-domain-security
source_filename: supersaas-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: supersaas.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: supersaas.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/supersaas-com/security/supersaas-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Booking
- Scheduling
- Software-as-a-Service
- Appointments
---
