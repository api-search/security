---
api_specs:
- filename: numbrs-openapi-generated.yml
  format: yaml
  label: Self-Custody API
  slug: numbrs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numbrs/openapi/_ae-authored/numbrs-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: selfcustody.io
  spf: false
hosts:
- cert_expires: Mar  9 21:30:11 2027 GMT
  host: selfcustody.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Self-Custody Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Self-Custody, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Self-Custody
provider_slug: numbrs
slug: numbrs-domain-security
source_filename: numbrs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: selfcustody.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 21:30:11 2027 GMT\n  hsts: false\ndomains:\n- domain: selfcustody.io\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/numbrs/security/numbrs-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Bitcoin
- Self-Custody
- Education
- Cryptocurrency
---
