---
api_specs:
- filename: sslmate-openapi-generated.yml
  format: yaml
  label: SSLMate API
  slug: sslmate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sslmate/openapi/_ae-authored/sslmate-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issuewild ";"
  - 0 iodef "mailto:security@opsmate.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: sslmate.com
  spf: true
hosts:
- cert_expires: May 23 23:59:59 2027 GMT
  host: sslmate.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SSLMate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SSLMate, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SSLMate
provider_slug: sslmate
slug: sslmate-domain-security
source_filename: sslmate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sslmate.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 23 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sslmate.com\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \";\"\n  - 0 iodef \"mailto:security@opsmate.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sslmate/security/sslmate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Security
- Monitoring
- SSL
- Certificate Transparency
- DevOps
---
