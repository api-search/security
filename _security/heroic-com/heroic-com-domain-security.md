---
api_specs:
- filename: heroic-com-openapi-generated.yml
  format: yaml
  label: Heroic API
  slug: heroic-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroic-com/openapi/_ae-authored/heroic-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: true
  domain: heroic.com
  spf: true
hosts:
- cert_expires: Jan 25 15:17:00 2027 GMT
  host: heroic.com
  hsts: true
  hsts_max_age: 604800
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 23 01:44:58 2027 GMT
  host: api.heroic.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: HEROIC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HEROIC, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: HEROIC
provider_slug: heroic-com
slug: heroic-com-domain-security
source_filename: heroic-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: heroic.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 15:17:00 2027 GMT\n  hsts: true\n  hsts_max_age: 604800\n- host: api.heroic.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 01:44:58 2027 GMT\n  hsts: false\ndomains:\n- domain: heroic.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/heroic-com/security/heroic-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Dark Web Monitoring
- Data Breach Detection
- Cybersecurity
- Threat Intelligence
---
