---
api_specs:
- filename: leap-legal-openapi-generated.yml
  format: yaml
  label: LEAP Legal Software API
  slug: leap-legal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap-legal/openapi/_ae-authored/leap-legal-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: leaplegalsoftware.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: leap.build
  spf: true
hosts:
- cert_expires: Mar  9 09:33:49 2027 GMT
  host: www.leaplegalsoftware.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: developer.leap.build
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: www.leap.build
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LEAP Legal Software Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LEAP Legal Software, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: LEAP Legal Software
provider_slug: leap-legal
slug: leap-legal-domain-security
source_filename: leap-legal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.leaplegalsoftware.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 09:33:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.leap.build\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: false\n- host: www.leap.build\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: leaplegalsoftware.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n- domain: leap.build\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/leap-legal/security/leap-legal-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Legal
- Legal Tech
- Practice Management
- Legal Accounting
- Trust Accounting
- Document Automation
---
