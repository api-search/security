---
api_specs:
- filename: trycombined-com-accounts-api-openapi.yml
  format: yaml
  label: Combined Accounts API
  slug: trycombined-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trycombined-com/openapi/trycombined-com-accounts-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: trycombined.com
  spf: true
hosts:
- cert_expires: Dec 27 06:12:09 2026 GMT
  host: trycombined.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Combined Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Combined, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Combined
provider_slug: trycombined-com
slug: trycombined-com-domain-security
source_filename: trycombined-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trycombined.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 27 06:12:09 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: trycombined.com\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trycombined-com/security/trycombined-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Data
- Artificial Intelligence
- Platform
- Managed
- Business
---
