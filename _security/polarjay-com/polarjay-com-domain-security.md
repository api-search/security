---
api_specs:
- filename: polarjay-com-api-openapi.json
  format: json
  label: PolarJay facts API API
  slug: polarjay-facts-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polarjay-com/openapi/_original/polarjay-com-api-openapi.json
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: polarjay.com
  spf: true
hosts:
- cert_expires: Feb  9 08:35:43 2027 GMT
  host: polarjay.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PolarJay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PolarJay, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PolarJay
provider_slug: polarjay-com
slug: polarjay-com-domain-security
source_filename: polarjay-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: polarjay.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 08:35:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: polarjay.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/polarjay-com/security/polarjay-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Visibility
- Branding
- Analytics
---
