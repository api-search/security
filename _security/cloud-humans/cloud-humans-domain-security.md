---
api_specs:
- filename: cloud-humans-openapi-generated.yml
  format: yaml
  label: Cloud Humans API
  slug: cloud-humans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloud-humans/openapi/_ae-authored/cloud-humans-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: cloudhumans.com
  spf: true
hosts:
- cert_expires: Mar  2 09:00:08 2027 GMT
  host: www.cloudhumans.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cloud Humans Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cloud Humans, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Cloud Humans
provider_slug: cloud-humans
slug: cloud-humans-domain-security
source_filename: cloud-humans-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cloudhumans.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 09:00:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cloudhumans.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cloud-humans/security/cloud-humans-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
---
