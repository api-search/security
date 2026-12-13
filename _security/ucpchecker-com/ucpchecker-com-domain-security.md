---
api_specs:
- filename: ucpchecker-com-openapi-generated.yml
  format: yaml
  label: UCP Checker API
  slug: ucpchecker-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ucpchecker-com/openapi/_ae-authored/ucpchecker-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: ucpchecker.com
  spf: true
hosts:
- cert_expires: Feb  7 15:38:21 2027 GMT
  host: ucpchecker.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: UCP Checker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UCP Checker, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: UCP Checker
provider_slug: ucpchecker-com
slug: ucpchecker-com-domain-security
source_filename: ucpchecker-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ucpchecker.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 15:38:21 2027 GMT\n  hsts: false\ndomains:\n- domain: ucpchecker.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ucpchecker-com/security/ucpchecker-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Validation
- Commerce
- Open Source
---
