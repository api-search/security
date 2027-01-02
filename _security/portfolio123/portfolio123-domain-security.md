---
api_specs:
- filename: portfolio123-openapi-generated.yml
  format: yaml
  label: Portfolio123 API
  slug: portfolio123-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portfolio123/openapi/_ae-authored/portfolio123-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: portfolio123.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: www.portfolio123.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Portfolio123 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Portfolio123, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Portfolio123
provider_slug: portfolio123
slug: portfolio123-domain-security
source_filename: portfolio123-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.portfolio123.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: portfolio123.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/portfolio123/security/portfolio123-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Research Tools
- Data Mining
- Artificial Intelligence
- Consulting Services
- Quantitative Investing
---
