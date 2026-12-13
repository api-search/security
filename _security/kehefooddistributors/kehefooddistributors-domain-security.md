---
api_specs:
- filename: kehefooddistributors-openapi-generated.yml
  format: yaml
  label: KeHE API
  slug: kehefooddistributors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kehefooddistributors/openapi/_ae-authored/kehefooddistributors-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: kehe.com
  spf: true
hosts:
- cert_expires: Jan 29 10:46:13 2027 GMT
  host: www.kehe.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: KeHE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KeHE, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: KeHE
provider_slug: kehefooddistributors
slug: kehefooddistributors-domain-security
source_filename: kehefooddistributors-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kehe.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 10:46:13 2027 GMT\n  hsts: null\ndomains:\n- domain: kehe.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kehefooddistributors/security/kehefooddistributors-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Food
- Distribution
- Retail
- Organic
- Natural
---
