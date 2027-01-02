---
api_specs:
- filename: lawhot-news-agent-api-openapi.yml
  format: yaml
  label: LAWHOT Agent API
  slug: lawhot-news-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawhot-news/openapi/lawhot-news-agent-api-openapi.yml
- filename: lawhot-news-dailies-api-openapi.yml
  format: yaml
  label: LAWHOT Dailies API
  slug: lawhot-news-dailies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawhot-news/openapi/lawhot-news-dailies-api-openapi.yml
- filename: lawhot-news-hot-topics-api-openapi.yml
  format: yaml
  label: LAWHOT Hot Topics API
  slug: lawhot-news-hot-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawhot-news/openapi/lawhot-news-hot-topics-api-openapi.yml
- filename: lawhot-news-items-api-openapi.yml
  format: yaml
  label: LAWHOT Items API
  slug: lawhot-news-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawhot-news/openapi/lawhot-news-items-api-openapi.yml
- filename: lawhot-news-monthlies-api-openapi.yml
  format: yaml
  label: LAWHOT Monthlies API
  slug: lawhot-news-monthlies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawhot-news/openapi/lawhot-news-monthlies-api-openapi.yml
- filename: lawhot-news-selected-api-openapi.yml
  format: yaml
  label: LAWHOT Selected API
  slug: lawhot-news-selected-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawhot-news/openapi/lawhot-news-selected-api-openapi.yml
- filename: lawhot-news-stories-api-openapi.yml
  format: yaml
  label: LAWHOT Stories API
  slug: lawhot-news-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawhot-news/openapi/lawhot-news-stories-api-openapi.yml
- filename: lawhot-news-weeklies-api-openapi.yml
  format: yaml
  label: LAWHOT Weeklies API
  slug: lawhot-news-weeklies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawhot-news/openapi/lawhot-news-weeklies-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lawhot.news
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: lawhot.news
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''lawhot.news'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: LAWHOT Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LAWHOT, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: LAWHOT
provider_slug: lawhot-news
slug: lawhot-news-domain-security
source_filename: lawhot-news-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lawhot.news\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''lawhot.news'\n  hsts: null\ndomains:\n- domain: lawhot.news\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lawhot-news/security/lawhot-news-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Legal
- News
- Aggregation
- Daily Digest
---
