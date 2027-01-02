---
api_specs:
- filename: uselemma-artifacts-api-openapi.yml
  format: yaml
  label: Lemma Artifacts API
  slug: uselemma-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uselemma/openapi/uselemma-artifacts-api-openapi.yml
- filename: uselemma-issues-api-openapi.yml
  format: yaml
  label: Lemma Issues API
  slug: uselemma-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uselemma/openapi/uselemma-issues-api-openapi.yml
- filename: uselemma-projects-api-openapi.yml
  format: yaml
  label: Lemma Projects API
  slug: uselemma-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uselemma/openapi/uselemma-projects-api-openapi.yml
- filename: uselemma-traces-api-openapi.yml
  format: yaml
  label: Lemma Traces API
  slug: uselemma-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uselemma/openapi/uselemma-traces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: uselemma.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb  2 00:35:37 2027 GMT
  host: www.uselemma.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  2 00:35:37 2027 GMT
  host: docs.uselemma.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  2 00:35:37 2027 GMT
  host: api.uselemma.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lemma Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lemma, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: Lemma
provider_slug: uselemma
slug: uselemma-domain-security
source_filename: uselemma-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.uselemma.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 00:35:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.uselemma.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 00:35:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.uselemma.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 00:35:37 2027 GMT\n  hsts: false\ndomains:\n- domain: uselemma.ai\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild\
  \ \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: false\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uselemma/security/uselemma-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- Observability
- Monitoring
- Tracing
- Developer Tools
- B2B
---
