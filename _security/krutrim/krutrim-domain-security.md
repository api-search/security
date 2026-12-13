---
api_specs:
- filename: krutrim-openapi-generated.yml
  format: yaml
  label: Krutrim Cloud API
  slug: krutrim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/krutrim/openapi/_ae-authored/krutrim-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: olakrutrim.com
  spf: true
hosts:
- cert_expires: Feb 18 23:59:59 2027 GMT
  host: www.olakrutrim.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Krutrim Cloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Krutrim Cloud, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Krutrim Cloud
provider_slug: krutrim
slug: krutrim-domain-security
source_filename: krutrim-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.olakrutrim.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: olakrutrim.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/krutrim/security/krutrim-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Cloud
- Artificial Intelligence
- Platform
- India
---
