---
api_specs:
- filename: keeper-openapi-generated.yml
  format: yaml
  label: Keeper Security API
  slug: keeper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keeper/openapi/_ae-authored/keeper-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "starfieldtech.com"
  - 0 issue "amazonaws.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: true
  domain: keepersecurity.com
  spf: true
hosts:
- cert_expires: Apr 11 23:59:59 2027 GMT
  host: www.keepersecurity.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Keeper Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Keeper Security, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Keeper Security
provider_slug: keeper
slug: keeper-domain-security
source_filename: keeper-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.keepersecurity.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: keepersecurity.com\n  dnssec: true\n  caa:\n  - 0 issue \"starfieldtech.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/keeper/security/keeper-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Password Management
- Privileged Access Management
- Secrets Management
- Remote Access
- Zero Trust
- Identity Security
- Enterprise Security
- MSP Solutions
---
