---
api_specs:
- filename: rightis-org-console-api-openapi.yml
  format: yaml
  label: Rightis Console API
  slug: rightis-org-console-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-console-api-openapi.yml
- filename: rightis-org-datasets-api-openapi.yml
  format: yaml
  label: Rightis Datasets API
  slug: rightis-org-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-datasets-api-openapi.yml
- filename: rightis-org-ip-assets-api-openapi.yml
  format: yaml
  label: Rightis Ip Assets API
  slug: rightis-org-ip-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-ip-assets-api-openapi.yml
- filename: rightis-org-licenses-api-openapi.yml
  format: yaml
  label: Rightis Licenses API
  slug: rightis-org-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-licenses-api-openapi.yml
- filename: rightis-org-persona-licenses-api-openapi.yml
  format: yaml
  label: Rightis Persona Licenses API
  slug: rightis-org-persona-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-persona-licenses-api-openapi.yml
- filename: rightis-org-proposals-api-openapi.yml
  format: yaml
  label: Rightis Proposals API
  slug: rightis-org-proposals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-proposals-api-openapi.yml
- filename: rightis-org-provenance-api-openapi.yml
  format: yaml
  label: Rightis Provenance API
  slug: rightis-org-provenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-provenance-api-openapi.yml
- filename: rightis-org-public-api-openapi.yml
  format: yaml
  label: Rightis Public API
  slug: rightis-org-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-public-api-openapi.yml
- filename: rightis-org-rights-api-openapi.yml
  format: yaml
  label: Rightis Rights API
  slug: rightis-org-rights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-rights-api-openapi.yml
- filename: rightis-org-rights-holders-api-openapi.yml
  format: yaml
  label: Rightis Rights Holders API
  slug: rightis-org-rights-holders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-rights-holders-api-openapi.yml
- filename: rightis-org-sandbox-api-openapi.yml
  format: yaml
  label: Rightis Sandbox API
  slug: rightis-org-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-sandbox-api-openapi.yml
- filename: rightis-org-settlements-api-openapi.yml
  format: yaml
  label: Rightis Settlements API
  slug: rightis-org-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-settlements-api-openapi.yml
- filename: rightis-org-usage-api-openapi.yml
  format: yaml
  label: Rightis Usage API
  slug: rightis-org-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-usage-api-openapi.yml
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
  domain: rightis.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 10:04:49 2027 GMT
  host: rightis.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rightis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rightis, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Rightis
provider_slug: rightis-org
slug: rightis-org-domain-security
source_filename: rightis-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rightis.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 10:04:49 2027 GMT\n  hsts: null\ndomains:\n- domain: rightis.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rightis-org/security/rightis-org-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Identity
- Rights
- Artificial Intelligence
- Registry
- Privacy
---
