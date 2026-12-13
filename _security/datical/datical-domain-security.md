---
api_specs:
- filename: datical-openapi-generated.yml
  format: yaml
  label: Datical API
  slug: datical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datical/openapi/_ae-authored/datical-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: liquibase.com
  spf: true
hosts:
- cert_expires: Jan 25 22:31:44 2027 GMT
  host: www.liquibase.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Datical Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Datical, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Datical
provider_slug: datical
slug: datical-domain-security
source_filename: datical-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.liquibase.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 22:31:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: liquibase.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datical/security/datical-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Database
- Change Management
- Governance
- DevOps
- Enterprise
---
