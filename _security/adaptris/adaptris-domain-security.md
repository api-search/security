---
api_specs:
- filename: adaptris-adapter-api-openapi.yml
  format: yaml
  label: Adaptris /adapter API
  slug: adaptris-adapter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptris/openapi/adaptris-adapter-api-openapi.yml
- filename: adaptris-adapter-component-checker-api-openapi.yml
  format: yaml
  label: Adaptris /adapter/component Checker API
  slug: adaptris-adapter-component-checker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptris/openapi/adaptris-adapter-component-checker-api-openapi.yml
- filename: adaptris-adapter-failed-messages-api-openapi.yml
  format: yaml
  label: Adaptris /adapter/failed Messages API
  slug: adaptris-adapter-failed-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptris/openapi/adaptris-adapter-failed-messages-api-openapi.yml
- filename: adaptris-adapter-metrics-api-openapi.yml
  format: yaml
  label: Adaptris /adapter/metrics API
  slug: adaptris-adapter-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptris/openapi/adaptris-adapter-metrics-api-openapi.yml
- filename: adaptris-adapter-platform-api-openapi.yml
  format: yaml
  label: Adaptris /adapter/platform API
  slug: adaptris-adapter-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptris/openapi/adaptris-adapter-platform-api-openapi.yml
- filename: adaptris-channel-api-openapi.yml
  format: yaml
  label: Adaptris /channel API
  slug: adaptris-channel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptris/openapi/adaptris-channel-api-openapi.yml
- filename: adaptris-channel-failed-messages-api-openapi.yml
  format: yaml
  label: Adaptris /channel/failed Messages API
  slug: adaptris-channel-failed-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptris/openapi/adaptris-channel-failed-messages-api-openapi.yml
- filename: adaptris-channel-metrics-api-openapi.yml
  format: yaml
  label: Adaptris /channel/metrics API
  slug: adaptris-channel-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptris/openapi/adaptris-channel-metrics-api-openapi.yml
- filename: adaptris-deprecated-api-openapi.yml
  format: yaml
  label: Adaptris Deprecated API
  slug: adaptris-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptris/openapi/adaptris-deprecated-api-openapi.yml
- filename: adaptris-workflow-api-openapi.yml
  format: yaml
  label: Adaptris /workflow API
  slug: adaptris-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptris/openapi/adaptris-workflow-api-openapi.yml
- filename: adaptris-workflow-failed-messages-api-openapi.yml
  format: yaml
  label: Adaptris /workflow/failed Messages API
  slug: adaptris-workflow-failed-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptris/openapi/adaptris-workflow-failed-messages-api-openapi.yml
- filename: adaptris-workflow-metrics-api-openapi.yml
  format: yaml
  label: Adaptris /workflow/metrics API
  slug: adaptris-workflow-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaptris/openapi/adaptris-workflow-metrics-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: adaptris.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
  - microsoft
hosts:
- host: adaptris.com
  https: false
  https_record:
    present: false
- host: www.adaptris.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Adaptris Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Adaptris, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Adaptris
provider_slug: adaptris
slug: adaptris-domain-security
source_filename: adaptris-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: adaptris.com\n  https_record:\n    present: false\n  https: false\n- host: www.adaptris.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: adaptris.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - globalsign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adaptris/security/adaptris-domain-security.yml
summary_line: DMARC
tags:
- Company
- Integration
- Messaging
- Cloud
---
