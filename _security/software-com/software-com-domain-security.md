---
api_specs:
- filename: software-com-analytics-api-openapi.yml
  format: yaml
  label: Software Analytics API
  slug: software-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/software-com/openapi/software-com-analytics-api-openapi.yml
- filename: software-com-cascadeanalytics-api-openapi.yml
  format: yaml
  label: Software Cascade Analytics API
  slug: software-com-cascadeanalytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/software-com/openapi/software-com-cascadeanalytics-api-openapi.yml
- filename: software-com-enterprise-api-openapi.yml
  format: yaml
  label: Software Enterprise API
  slug: software-com-enterprise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/software-com/openapi/software-com-enterprise-api-openapi.yml
- filename: software-com-enterprises-api-openapi.yml
  format: yaml
  label: Software Enterprises API
  slug: software-com-enterprises-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/software-com/openapi/software-com-enterprises-api-openapi.yml
- filename: software-com-getusageconfig-api-openapi.yml
  format: yaml
  label: Software Get Usage Config API
  slug: software-com-getusageconfig-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/software-com/openapi/software-com-getusageconfig-api-openapi.yml
- filename: software-com-keys-api-openapi.yml
  format: yaml
  label: Software Keys API
  slug: software-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/software-com/openapi/software-com-keys-api-openapi.yml
- filename: software-com-manage-api-openapi.yml
  format: yaml
  label: Software Manage API
  slug: software-com-manage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/software-com/openapi/software-com-manage-api-openapi.yml
- filename: software-com-organization-api-openapi.yml
  format: yaml
  label: Software Organization API
  slug: software-com-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/software-com/openapi/software-com-organization-api-openapi.yml
- filename: software-com-organizations-api-openapi.yml
  format: yaml
  label: Software Organizations API
  slug: software-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/software-com/openapi/software-com-organizations-api-openapi.yml
- filename: software-com-orgs-api-openapi.yml
  format: yaml
  label: Software Orgs API
  slug: software-com-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/software-com/openapi/software-com-orgs-api-openapi.yml
- filename: software-com-teams-api-openapi.yml
  format: yaml
  label: Software Teams API
  slug: software-com-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/software-com/openapi/software-com-teams-api-openapi.yml
- filename: software-com-v2alpha-api-openapi.yml
  format: yaml
  label: Software V2alpha API
  slug: software-com-v2alpha-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/software-com/openapi/software-com-v2alpha-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 iodef "mailto:cody@software.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: software.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
  - openai
hosts:
- host: software.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Software Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Software, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Software
provider_slug: software-com
slug: software-com-domain-security
source_filename: software-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: software.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: software.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:cody@software.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/software-com/security/software-com-domain-security.yml
summary_line: DMARC
tags:
- Company
- Software
- Integration
- Enterprise
---
