---
api_specs:
- filename: withcabin-com-openapi-generated.yml
  format: yaml
  label: Cabin API
  slug: withcabin-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withcabin-com/openapi/_ae-authored/withcabin-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: withcabin.com
  spf: true
hosts:
- cert_expires: Apr 15 23:59:59 2027 GMT
  host: withcabin.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cabin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cabin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cabin
provider_slug: withcabin-com
slug: withcabin-com-domain-security
source_filename: withcabin-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: withcabin.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: withcabin.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/withcabin-com/security/withcabin-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Analytics
- Privacy
- Carbon-conscious
- Web
- Open Source
---
