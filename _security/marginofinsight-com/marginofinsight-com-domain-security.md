---
api_specs:
- filename: marginofinsight-com-account-api-openapi.yml
  format: yaml
  label: Margin of Insight Account API
  slug: marginofinsight-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marginofinsight-com/openapi/marginofinsight-com-account-api-openapi.yml
- filename: marginofinsight-com-coverage-api-openapi.yml
  format: yaml
  label: Margin of Insight Coverage API
  slug: marginofinsight-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marginofinsight-com/openapi/marginofinsight-com-coverage-api-openapi.yml
- filename: marginofinsight-com-research-api-openapi.yml
  format: yaml
  label: Margin of Insight Research API
  slug: marginofinsight-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marginofinsight-com/openapi/marginofinsight-com-research-api-openapi.yml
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
  domain: marginofinsight.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 15:05:27 2027 GMT
  host: marginofinsight.com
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
- cert_expires: Feb  6 11:32:17 2027 GMT
  host: app.marginofinsight.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Margin of Insight Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Margin of Insight, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Margin of Insight
provider_slug: marginofinsight-com
slug: marginofinsight-com-domain-security
source_filename: marginofinsight-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: marginofinsight.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 15:05:27 2027 GMT\n  hsts: false\n- host: app.marginofinsight.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 11:32:17 2027 GMT\n  hsts: false\ndomains:\n- domain: marginofinsight.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/marginofinsight-com/security/marginofinsight-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Equity Research
- Financial Data
- AI Agents
- US‑Listed SEC Filers
---
