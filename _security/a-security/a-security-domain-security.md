---
api_specs:
- filename: a-security-openapi-generated.yml
  format: yaml
  label: A Security API
  slug: a-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-security/openapi/_ae-authored/a-security-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: a.security
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: comeet.com
  spf: true
hosts:
- cert_expires: Feb 13 03:28:21 2027 GMT
  host: a.security
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 29 01:22:00 2027 GMT
  host: developers.comeet.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: A Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for A Security, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: A Security
provider_slug: a-security
slug: a-security-domain-security
source_filename: a-security-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: a.security\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 03:28:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.comeet.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 01:22:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: a.security\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n- domain: comeet.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/a-security/security/a-security-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Security
- Cybersecurity
- Offensive Security
- Penetration Testing
- Attack Path Management
- Autonomous Remediation
- AI Security
- Vulnerability Management
---
