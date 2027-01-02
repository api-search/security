---
api_specs:
- filename: brainhi-agent-api-openapi.yml
  format: yaml
  label: BrainHi Agent API
  slug: brainhi-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainhi/openapi/brainhi-agent-api-openapi.yml
- filename: brainhi-brainhi-support-api-openapi.yml
  format: yaml
  label: BrainHi BrainHi Support API
  slug: brainhi-brainhi-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainhi/openapi/brainhi-brainhi-support-api-openapi.yml
- filename: brainhi-favicon-ico-api-openapi.yml
  format: yaml
  label: BrainHi Favicon.ico API
  slug: brainhi-favicon-ico-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainhi/openapi/brainhi-favicon-ico-api-openapi.yml
- filename: brainhi-healthz-api-openapi.yml
  format: yaml
  label: BrainHi Healthz API
  slug: brainhi-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainhi/openapi/brainhi-healthz-api-openapi.yml
- filename: brainhi-help-center-api-openapi.yml
  format: yaml
  label: BrainHi help center API
  slug: brainhi-help-center-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainhi/openapi/brainhi-help-center-api-openapi.yml
- filename: brainhi-help-center-css-api-openapi.yml
  format: yaml
  label: BrainHi Help Center.css API
  slug: brainhi-help-center-css-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainhi/openapi/brainhi-help-center-css-api-openapi.yml
- filename: brainhi-widget-api-openapi.yml
  format: yaml
  label: BrainHi Widget API
  slug: brainhi-widget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainhi/openapi/brainhi-widget-api-openapi.yml
- filename: brainhi-widget-js-api-openapi.yml
  format: yaml
  label: BrainHi Widget.js API
  slug: brainhi-widget-js-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brainhi/openapi/brainhi-widget-js-api-openapi.yml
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
  domain: brainhi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
  - stripe
hosts:
- cert_expires: Jan 28 09:30:02 2027 GMT
  host: www.brainhi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BrainHi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BrainHi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: BrainHi
provider_slug: brainhi
slug: brainhi-domain-security
source_filename: brainhi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.brainhi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 09:30:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: brainhi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brainhi/security/brainhi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Healthcare
- Government
- Enterprise
- Call Center
- Front Desk
- Patient Communication
- Compliance
---
