---
api_specs:
- filename: verixid-com-openapi-generated.yml
  format: yaml
  label: VeriXID API
  slug: verixid-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verixid-com/openapi/_ae-authored/verixid-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-11-27'
    index:
    - alpn:
      - https
      target: verixid.com
    published: true
  dnssec: true
  domain: verixid.com
  spf: true
hosts:
- cert_expires: Feb 14 22:33:43 2027 GMT
  host: verixid.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VeriXID Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VeriXID, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: VeriXID
provider_slug: verixid-com
slug: verixid-com-domain-security
source_filename: verixid-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: verixid.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 22:33:43 2027 GMT\n  hsts: false\ndomains:\n- domain: verixid.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-27'\n    published: true\n    index:\n    - target: verixid.com\n      alpn:\n      - https\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/verixid-com/security/verixid-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Digital Trust
- Cryptography
- Verification
- Privacy
---
