---
api_specs:
- filename: nonobench-com-compare-api-openapi.yml
  format: yaml
  label: Nonobench Compare API
  slug: nonobench-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nonobench-com/openapi/nonobench-com-compare-api-openapi.yml
- filename: nonobench-com-families-api-openapi.yml
  format: yaml
  label: Nonobench Families API
  slug: nonobench-com-families-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nonobench-com/openapi/nonobench-com-families-api-openapi.yml
- filename: nonobench-com-health-api-openapi.yml
  format: yaml
  label: Nonobench Health API
  slug: nonobench-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nonobench-com/openapi/nonobench-com-health-api-openapi.yml
- filename: nonobench-com-leaderboard-api-openapi.yml
  format: yaml
  label: Nonobench Leaderboard API
  slug: nonobench-com-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nonobench-com/openapi/nonobench-com-leaderboard-api-openapi.yml
- filename: nonobench-com-models-api-openapi.yml
  format: yaml
  label: Nonobench Models API
  slug: nonobench-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nonobench-com/openapi/nonobench-com-models-api-openapi.yml
- filename: nonobench-com-providers-api-openapi.yml
  format: yaml
  label: Nonobench Providers API
  slug: nonobench-com-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nonobench-com/openapi/nonobench-com-providers-api-openapi.yml
- filename: nonobench-com-puzzles-api-openapi.yml
  format: yaml
  label: Nonobench Puzzles API
  slug: nonobench-com-puzzles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nonobench-com/openapi/nonobench-com-puzzles-api-openapi.yml
- filename: nonobench-com-runs-api-openapi.yml
  format: yaml
  label: Nonobench Runs API
  slug: nonobench-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nonobench-com/openapi/nonobench-com-runs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: nonobench.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 20:55:59 2027 GMT
  host: nonobench.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 20:55:52 2027 GMT
  host: www.nonobench.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nonobench Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nonobench, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Nonobench
provider_slug: nonobench-com
slug: nonobench-com-domain-security
source_filename: nonobench-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nonobench.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 20:55:59 2027 GMT\n  hsts: false\n- host: www.nonobench.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 20:55:52 2027 GMT\n  hsts: false\ndomains:\n- domain: nonobench.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nonobench-com/security/nonobench-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Artificial Intelligence
- Benchmarks
- LLM
- Nonogram
- Puzzle
---
