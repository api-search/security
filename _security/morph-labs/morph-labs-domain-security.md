---
api_specs:
- filename: morph-labs-apply-api-openapi.yml
  format: yaml
  label: Morph Apply API
  slug: morph-labs-apply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morph-labs/openapi/morph-labs-apply-api-openapi.yml
- filename: morph-labs-embeddings-api-openapi.yml
  format: yaml
  label: Morph Embeddings API
  slug: morph-labs-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morph-labs/openapi/morph-labs-embeddings-api-openapi.yml
- filename: morph-labs-rerank-api-openapi.yml
  format: yaml
  label: Morph Rerank API
  slug: morph-labs-rerank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morph-labs/openapi/morph-labs-rerank-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: morphllm.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - ';; Warning: ID mismatch: expected ID 641, got 34080'
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: morph.so
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 15 05:34:48 2027 GMT
  host: morphllm.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 00:31:58 2027 GMT
  host: cloud.morph.so
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 13:13:07 2027 GMT
  host: docs.morphllm.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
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
name: Morph Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Morph, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Morph
provider_slug: morph-labs
slug: morph-labs-domain-security
source_filename: morph-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: morphllm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 05:34:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: cloud.morph.so\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 00:31:58 2027 GMT\n  hsts: null\n- host: docs.morphllm.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 13:13:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: morphllm.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\
  \n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: morph.so\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - ';; Warning: ID mismatch: expected ID 641, got 34080'\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/morph-labs/security/morph-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Code Editing
- Fast Apply
- Embeddings
- Sandbox
---
