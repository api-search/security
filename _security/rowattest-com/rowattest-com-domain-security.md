---
api_specs:
- filename: rowattest-com-attestations-api-openapi.yml
  format: yaml
  label: RowAttest Attestations API
  slug: rowattest-com-attestations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rowattest-com/openapi/rowattest-com-attestations-api-openapi.yml
- filename: rowattest-com-projects-api-openapi.yml
  format: yaml
  label: RowAttest Projects API
  slug: rowattest-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rowattest-com/openapi/rowattest-com-projects-api-openapi.yml
- filename: rowattest-com-runs-api-openapi.yml
  format: yaml
  label: RowAttest Runs API
  slug: rowattest-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rowattest-com/openapi/rowattest-com-runs-api-openapi.yml
- filename: rowattest-com-verify-api-openapi.yml
  format: yaml
  label: RowAttest Verify API
  slug: rowattest-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rowattest-com/openapi/rowattest-com-verify-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: rowattest.com
  spf: true
hosts:
- cert_expires: Feb 15 22:25:54 2027 GMT
  host: rowattest.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RowAttest Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RowAttest, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: RowAttest
provider_slug: rowattest-com
slug: rowattest-com-domain-security
source_filename: rowattest-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rowattest.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 22:25:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rowattest.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rowattest-com/security/rowattest-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Security
- Supabase
- RLS
- Data Protection
- Software-as-a-Service
---
