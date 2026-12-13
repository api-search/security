---
api_specs:
- filename: azul-openapi-generated.yml
  format: yaml
  label: Azul API
  slug: azul-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azul/openapi/_ae-authored/azul-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: azul.com
  spf: true
hosts:
- cert_expires: Mar  7 07:22:34 2027 GMT
  host: azul.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Azul Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Azul, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Azul
provider_slug: azul
slug: azul-domain-security
source_filename: azul-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: azul.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 07:22:34 2027 GMT\n  hsts: false\ndomains:\n- domain: azul.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/azul/security/azul-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Java
- Cloud
- Performance
- Security
- Enterprise
---
