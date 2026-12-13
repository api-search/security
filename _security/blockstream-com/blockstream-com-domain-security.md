---
api_specs:
- filename: blockstream-com-openapi-generated.yml
  format: yaml
  label: Blockstream API
  slug: blockstream-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockstream-com/openapi/_ae-authored/blockstream-com-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: blockstream.com
  spf: true
hosts:
- cert_expires: Feb 11 09:57:00 2027 GMT
  host: blockstream.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Blockstream Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blockstream, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Blockstream
provider_slug: blockstream-com
slug: blockstream-com-domain-security
source_filename: blockstream-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blockstream.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 09:57:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: blockstream.com\n  dnssec: true\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blockstream-com/security/blockstream-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Bitcoin
- Blockchain
- Infrastructure
- Wallets
---
