---
api_specs:
- filename: tickerz-com-arena-api-openapi.yml
  format: yaml
  label: Tickerz Arena API
  slug: tickerz-com-arena-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerz-com/openapi/tickerz-com-arena-api-openapi.yml
- filename: tickerz-com-assets-api-openapi.yml
  format: yaml
  label: Tickerz Assets API
  slug: tickerz-com-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerz-com/openapi/tickerz-com-assets-api-openapi.yml
- filename: tickerz-com-changelog-api-openapi.yml
  format: yaml
  label: Tickerz Changelog API
  slug: tickerz-com-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerz-com/openapi/tickerz-com-changelog-api-openapi.yml
- filename: tickerz-com-index-api-openapi.yml
  format: yaml
  label: Tickerz Index API
  slug: tickerz-com-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerz-com/openapi/tickerz-com-index-api-openapi.yml
- filename: tickerz-com-machine-tier-api-openapi.yml
  format: yaml
  label: Tickerz Machine tier API
  slug: tickerz-com-machine-tier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerz-com/openapi/tickerz-com-machine-tier-api-openapi.yml
- filename: tickerz-com-questions-api-openapi.yml
  format: yaml
  label: Tickerz Questions API
  slug: tickerz-com-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerz-com/openapi/tickerz-com-questions-api-openapi.yml
- filename: tickerz-com-receipts-api-openapi.yml
  format: yaml
  label: Tickerz Receipts API
  slug: tickerz-com-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerz-com/openapi/tickerz-com-receipts-api-openapi.yml
- filename: tickerz-com-status-api-openapi.yml
  format: yaml
  label: Tickerz Status API
  slug: tickerz-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerz-com/openapi/tickerz-com-status-api-openapi.yml
- filename: tickerz-com-tape-api-openapi.yml
  format: yaml
  label: Tickerz Tape API
  slug: tickerz-com-tape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerz-com/openapi/tickerz-com-tape-api-openapi.yml
- filename: tickerz-com-terminal-api-openapi.yml
  format: yaml
  label: Tickerz Terminal API
  slug: tickerz-com-terminal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerz-com/openapi/tickerz-com-terminal-api-openapi.yml
- filename: tickerz-com-webhooks-api-openapi.yml
  format: yaml
  label: Tickerz Webhooks API
  slug: tickerz-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerz-com/openapi/tickerz-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tickerz.com
  mta_sts: true
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Mar 14 06:55:33 2027 GMT
  host: tickerz.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tickerz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tickerz, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tickerz
provider_slug: tickerz-com
slug: tickerz-com-domain-security
source_filename: tickerz-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tickerz.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 06:55:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tickerz.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tickerz-com/security/tickerz-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Finance
- Cryptocurrency
- Data
- Index
---
