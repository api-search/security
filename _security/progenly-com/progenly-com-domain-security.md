---
api_specs:
- filename: progenly-com-births-api-openapi.yml
  format: yaml
  label: Progenly Births API
  slug: progenly-com-births-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/progenly-com/openapi/progenly-com-births-api-openapi.yml
- filename: progenly-com-merges-api-openapi.yml
  format: yaml
  label: Progenly Merges API
  slug: progenly-com-merges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/progenly-com/openapi/progenly-com-merges-api-openapi.yml
- filename: progenly-com-revocations-api-openapi.yml
  format: yaml
  label: Progenly Revocations API
  slug: progenly-com-revocations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/progenly-com/openapi/progenly-com-revocations-api-openapi.yml
- filename: progenly-com-stats-api-openapi.yml
  format: yaml
  label: Progenly Stats API
  slug: progenly-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/progenly-com/openapi/progenly-com-stats-api-openapi.yml
- filename: progenly-com-verify-api-openapi.yml
  format: yaml
  label: Progenly Verify API
  slug: progenly-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/progenly-com/openapi/progenly-com-verify-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: progenly.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  3 12:18:00 2027 GMT
  host: progenly.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Progenly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Progenly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Progenly
provider_slug: progenly-com
slug: progenly-com-domain-security
source_filename: progenly-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: progenly.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 12:18:00 2027 GMT\n  hsts: false\ndomains:\n- domain: progenly.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/progenly-com/security/progenly-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Agents
- Memory Recombination
- Platform
- Child Agent
---
