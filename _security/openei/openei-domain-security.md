---
api_specs:
- filename: openei-openapi-generated.yml
  format: yaml
  label: OpenEI Utility Rates API
  slug: utility-rates
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openei/openapi/_ae-authored/openei-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: openei.org
  spf: true
hosts:
- cert_expires: Jan 28 23:59:59 2027 GMT
  host: openei.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OpenEI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenEI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: OpenEI
provider_slug: openei
slug: openei-domain-security
source_filename: openei-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openei.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: openei.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openei/security/openei-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- Data
- Open Source
- Community
- Research
---
