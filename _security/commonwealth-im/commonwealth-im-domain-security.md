---
api_specs:
- filename: commonwealth-im-openapi-generated.yml
  format: yaml
  label: Commonwealth API
  slug: commonwealth-im-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commonwealth-im/openapi/_ae-authored/commonwealth-im-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: commonwealth.im
  spf: true
hosts:
- cert_expires: Jan 30 02:02:53 2027 GMT
  host: commonwealth.im
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Commonwealth Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Commonwealth, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Commonwealth
provider_slug: commonwealth-im
slug: commonwealth-im-domain-security
source_filename: commonwealth-im-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: commonwealth.im\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 02:02:53 2027 GMT\n  hsts: false\ndomains:\n- domain: commonwealth.im\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/commonwealth-im/security/commonwealth-im-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
