---
api_specs:
- filename: arxiv-oai-pmh-api-openapi.yml
  format: yaml
  label: arXiv OAI-PMH API
  slug: arxiv-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arxiv/openapi/arxiv-oai-pmh-api-openapi.yml
- filename: arxiv-query-api-openapi.yml
  format: yaml
  label: arXiv Query API
  slug: arxiv-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arxiv/openapi/arxiv-query-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: arxiv.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
hosts:
- cert_expires: Jan  2 22:07:05 2027 GMT
  host: arxiv.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 19:57:15 2027 GMT
  host: info.arxiv.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  2 22:07:05 2027 GMT
  host: rss.arxiv.org
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: arXiv Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for arXiv, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: arXiv
provider_slug: arxiv
slug: arxiv-domain-security
source_filename: arxiv-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: arxiv.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 22:07:05 2027 GMT\n  hsts: false\n- host: info.arxiv.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 19:57:15 2027 GMT\n  hsts: false\n- host: rss.arxiv.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 22:07:05 2027 GMT\n  hsts: true\n  hsts_max_age: 300\ndomains:\n- domain: arxiv.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arxiv/security/arxiv-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Scholarly Publishing
- Preprints
- Open Access
- Research
- Open Source
- Public APIs
- Research Data
- OAI-PMH
- Research Repository
- Science
---
