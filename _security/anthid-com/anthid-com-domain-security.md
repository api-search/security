---
api_specs:
- filename: anthid-com-account-manual-controls-api-openapi.yml
  format: yaml
  label: anthid-com Account Manual Controls API
  slug: anthid-com-account-manual-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-account-manual-controls-api-openapi.yml
- filename: anthid-com-account-risk-controls-api-openapi.yml
  format: yaml
  label: anthid-com Account Risk Controls API
  slug: anthid-com-account-risk-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-account-risk-controls-api-openapi.yml
- filename: anthid-com-account-time-controls-api-openapi.yml
  format: yaml
  label: anthid-com Account Time Controls API
  slug: anthid-com-account-time-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-account-time-controls-api-openapi.yml
- filename: anthid-com-control-evaluation-api-openapi.yml
  format: yaml
  label: anthid-com Control Evaluation API
  slug: anthid-com-control-evaluation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-control-evaluation-api-openapi.yml
- filename: anthid-com-effective-controls-api-openapi.yml
  format: yaml
  label: anthid-com Effective Controls API
  slug: anthid-com-effective-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-effective-controls-api-openapi.yml
- filename: anthid-com-organization-controls-api-openapi.yml
  format: yaml
  label: anthid-com Organization Controls API
  slug: anthid-com-organization-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-organization-controls-api-openapi.yml
- filename: anthid-com-symbol-manual-controls-api-openapi.yml
  format: yaml
  label: anthid-com Symbol Manual Controls API
  slug: anthid-com-symbol-manual-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-symbol-manual-controls-api-openapi.yml
- filename: anthid-com-symbol-risk-controls-api-openapi.yml
  format: yaml
  label: anthid-com Symbol Risk Controls API
  slug: anthid-com-symbol-risk-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-symbol-risk-controls-api-openapi.yml
- filename: anthid-com-symbol-time-controls-api-openapi.yml
  format: yaml
  label: anthid-com Symbol Time Controls API
  slug: anthid-com-symbol-time-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-symbol-time-controls-api-openapi.yml
- filename: anthid-com-accounts-api-openapi.yml
  format: yaml
  label: anthid-com Accounts API
  slug: anthid-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-accounts-api-openapi.yml
- filename: anthid-com-billing-api-openapi.yml
  format: yaml
  label: anthid-com Billing API
  slug: anthid-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-billing-api-openapi.yml
- filename: anthid-com-broker-credentials-api-openapi.yml
  format: yaml
  label: anthid-com Broker Credentials API
  slug: anthid-com-broker-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-broker-credentials-api-openapi.yml
- filename: anthid-com-connections-api-openapi.yml
  format: yaml
  label: anthid-com Connections API
  slug: anthid-com-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-connections-api-openapi.yml
- filename: anthid-com-instruments-api-openapi.yml
  format: yaml
  label: anthid-com Instruments API
  slug: anthid-com-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-instruments-api-openapi.yml
- filename: anthid-com-intents-api-openapi.yml
  format: yaml
  label: anthid-com Intents API
  slug: anthid-com-intents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-intents-api-openapi.yml
- filename: anthid-com-ledger-api-openapi.yml
  format: yaml
  label: anthid-com Ledger API
  slug: anthid-com-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-ledger-api-openapi.yml
- filename: anthid-com-organizations-api-openapi.yml
  format: yaml
  label: anthid-com Organizations API
  slug: anthid-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anthid-com/openapi/anthid-com-organizations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: anthid.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: anthid.com
  https: false
  https_record:
    present: false
- host: docs.anthid.com
  https: false
  https_record:
    present: false
- host: api.anthid.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: anthid-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for anthid-com, probed live across 3 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: anthid-com
provider_slug: anthid-com
slug: anthid-com-domain-security
source_filename: anthid-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: anthid.com\n  https_record:\n    present: false\n  https: false\n- host: docs.anthid.com\n  https_record:\n    present: false\n  https: false\n- host: api.anthid.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: anthid.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/anthid-com/security/anthid-com-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Company
---
