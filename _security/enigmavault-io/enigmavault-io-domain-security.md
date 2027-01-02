---
api_specs:
- filename: enigmavault-io-cardvault-api-openapi.yml
  format: yaml
  label: Enigma Vault Card Vault API
  slug: enigmavault-io-cardvault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enigmavault-io/openapi/enigmavault-io-cardvault-api-openapi.yml
description: ''
domains:
- caa:
  - 0 iodef "mailto:support@enigmavault.io"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: true
  domain: enigmavault.io
  spf: true
hosts:
- cert_expires: Feb  4 11:31:04 2027 GMT
  host: www.enigmavault.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Enigma Vault Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Enigma Vault, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Enigma Vault
provider_slug: enigmavault-io
slug: enigmavault-io-domain-security
source_filename: enigmavault-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.enigmavault.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 11:31:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: enigmavault.io\n  dnssec: true\n  caa:\n  - 0 iodef \"mailto:support@enigmavault.io\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/enigmavault-io/security/enigmavault-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Data Security
- Tokenization
- Encryption
- PII Protection
- Evidence‑Grounded AI
- Developer API
- PCI DSS
- SOC 2
---
