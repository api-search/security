---
api_specs:
- filename: caution-openapi-generated.yml
  format: yaml
  label: Caution API
  slug: caution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/caution/openapi/_ae-authored/caution-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: caution.co
  spf: true
hosts:
- cert_expires: Feb  5 08:07:39 2027 GMT
  host: caution.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Caution Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Caution, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Caution
provider_slug: caution
slug: caution-domain-security
source_filename: caution-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: caution.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 08:07:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: caution.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/caution/security/caution-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Compute
- Security
- Verifiable
- Enclaves
---
