---
api_specs:
- filename: themailx-com-openapi-generated.yml
  format: yaml
  label: mailX API
  slug: themailx-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/themailx-com/openapi/_ae-authored/themailx-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: themailx.com
  spf: true
hosts:
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: themailx.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: mailX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for mailX, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: mailX
provider_slug: themailx-com
slug: themailx-com-domain-security
source_filename: themailx-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: themailx.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: themailx.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/themailx-com/security/themailx-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Email
- DNS
- Authentication
---
