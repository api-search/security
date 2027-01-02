---
api_specs:
- filename: openrelay-account-api-openapi.yml
  format: yaml
  label: OpenRelay Account API
  slug: openrelay-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrelay/openapi/openrelay-account-api-openapi.yml
- filename: openrelay-api-keys-api-openapi.yml
  format: yaml
  label: OpenRelay API Keys API
  slug: openrelay-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrelay/openapi/openrelay-api-keys-api-openapi.yml
- filename: openrelay-batches-api-openapi.yml
  format: yaml
  label: OpenRelay Batches API
  slug: openrelay-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrelay/openapi/openrelay-batches-api-openapi.yml
- filename: openrelay-billing-api-openapi.yml
  format: yaml
  label: OpenRelay Billing API
  slug: openrelay-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrelay/openapi/openrelay-billing-api-openapi.yml
- filename: openrelay-catalog-api-openapi.yml
  format: yaml
  label: OpenRelay Catalog API
  slug: openrelay-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrelay/openapi/openrelay-catalog-api-openapi.yml
- filename: openrelay-clusters-api-openapi.yml
  format: yaml
  label: OpenRelay Clusters API
  slug: openrelay-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrelay/openapi/openrelay-clusters-api-openapi.yml
- filename: openrelay-files-api-openapi.yml
  format: yaml
  label: OpenRelay Files API
  slug: openrelay-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrelay/openapi/openrelay-files-api-openapi.yml
- filename: openrelay-internal-api-openapi.yml
  format: yaml
  label: OpenRelay Internal API
  slug: openrelay-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrelay/openapi/openrelay-internal-api-openapi.yml
- filename: openrelay-organizations-api-openapi.yml
  format: yaml
  label: OpenRelay Organizations API
  slug: openrelay-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrelay/openapi/openrelay-organizations-api-openapi.yml
- filename: openrelay-provider-api-openapi.yml
  format: yaml
  label: OpenRelay Provider API
  slug: openrelay-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrelay/openapi/openrelay-provider-api-openapi.yml
- filename: openrelay-registry-credentials-api-openapi.yml
  format: yaml
  label: OpenRelay Registry Credentials API
  slug: openrelay-registry-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrelay/openapi/openrelay-registry-credentials-api-openapi.yml
- filename: openrelay-runners-api-openapi.yml
  format: yaml
  label: OpenRelay Runners API
  slug: openrelay-runners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrelay/openapi/openrelay-runners-api-openapi.yml
- filename: openrelay-snapshots-api-openapi.yml
  format: yaml
  label: OpenRelay Snapshots API
  slug: openrelay-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrelay/openapi/openrelay-snapshots-api-openapi.yml
- filename: openrelay-ssh-keys-api-openapi.yml
  format: yaml
  label: OpenRelay SSH Keys API
  slug: openrelay-ssh-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrelay/openapi/openrelay-ssh-keys-api-openapi.yml
- filename: openrelay-transfers-api-openapi.yml
  format: yaml
  label: OpenRelay Transfers API
  slug: openrelay-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrelay/openapi/openrelay-transfers-api-openapi.yml
- filename: openrelay-usage-api-openapi.yml
  format: yaml
  label: OpenRelay Usage API
  slug: openrelay-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrelay/openapi/openrelay-usage-api-openapi.yml
- filename: openrelay-webhooks-api-openapi.yml
  format: yaml
  label: OpenRelay Webhooks API
  slug: openrelay-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrelay/openapi/openrelay-webhooks-api-openapi.yml
- filename: openrelay-vms-api-openapi.yml
  format: yaml
  label: OpenRelay V Ms API
  slug: openrelay-vms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openrelay/openapi/openrelay-vms-api-openapi.yml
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
  dnssec: true
  dnssec_validated: true
  domain: openrelay.inc
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Mar 10 20:58:55 2027 GMT
  host: www.openrelay.inc
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 09:05:32 2027 GMT
  host: docs.openrelay.inc
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  8 00:43:12 2027 GMT
  host: inference.openrelay.inc
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OpenRelay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenRelay, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: OpenRelay
provider_slug: openrelay
slug: openrelay-domain-security
source_filename: openrelay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openrelay.inc\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 20:58:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.openrelay.inc\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 09:05:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: inference.openrelay.inc\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  8 00:43:12 2027 GMT\n  hsts: null\ndomains:\n- domain: openrelay.inc\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openrelay/security/openrelay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- GPU
- Inference
- Artificial Intelligence
- Machine Learning
- Cloud Compute
- Infrastructure
- OpenAI-Compatible
- GPU Cloud
- LLM
---
