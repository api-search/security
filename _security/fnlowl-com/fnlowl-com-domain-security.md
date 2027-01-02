---
api_specs:
- filename: fnlowl-com-advisor-api-openapi.yml
  format: yaml
  label: FnlOwl Advisor API
  slug: fnlowl-com-advisor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fnlowl-com/openapi/fnlowl-com-advisor-api-openapi.yml
- filename: fnlowl-com-analytics-api-openapi.yml
  format: yaml
  label: FnlOwl Analytics API
  slug: fnlowl-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fnlowl-com/openapi/fnlowl-com-analytics-api-openapi.yml
- filename: fnlowl-com-billing-api-openapi.yml
  format: yaml
  label: FnlOwl Billing API
  slug: fnlowl-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fnlowl-com/openapi/fnlowl-com-billing-api-openapi.yml
- filename: fnlowl-com-campaigns-api-openapi.yml
  format: yaml
  label: FnlOwl Campaigns API
  slug: fnlowl-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fnlowl-com/openapi/fnlowl-com-campaigns-api-openapi.yml
- filename: fnlowl-com-capture-api-openapi.yml
  format: yaml
  label: FnlOwl Capture API
  slug: fnlowl-com-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fnlowl-com/openapi/fnlowl-com-capture-api-openapi.yml
- filename: fnlowl-com-chat-api-openapi.yml
  format: yaml
  label: FnlOwl Chat API
  slug: fnlowl-com-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fnlowl-com/openapi/fnlowl-com-chat-api-openapi.yml
- filename: fnlowl-com-developer-api-openapi.yml
  format: yaml
  label: FnlOwl Developer API
  slug: fnlowl-com-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fnlowl-com/openapi/fnlowl-com-developer-api-openapi.yml
- filename: fnlowl-com-email-api-openapi.yml
  format: yaml
  label: FnlOwl Email API
  slug: fnlowl-com-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fnlowl-com/openapi/fnlowl-com-email-api-openapi.yml
- filename: fnlowl-com-identity-api-openapi.yml
  format: yaml
  label: FnlOwl Identity API
  slug: fnlowl-com-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fnlowl-com/openapi/fnlowl-com-identity-api-openapi.yml
- filename: fnlowl-com-integrations-api-openapi.yml
  format: yaml
  label: FnlOwl Integrations API
  slug: fnlowl-com-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fnlowl-com/openapi/fnlowl-com-integrations-api-openapi.yml
- filename: fnlowl-com-leads-api-openapi.yml
  format: yaml
  label: FnlOwl Leads API
  slug: fnlowl-com-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fnlowl-com/openapi/fnlowl-com-leads-api-openapi.yml
- filename: fnlowl-com-oauth-api-openapi.yml
  format: yaml
  label: FnlOwl OAuth API
  slug: fnlowl-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fnlowl-com/openapi/fnlowl-com-oauth-api-openapi.yml
- filename: fnlowl-com-sequences-api-openapi.yml
  format: yaml
  label: FnlOwl Sequences API
  slug: fnlowl-com-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fnlowl-com/openapi/fnlowl-com-sequences-api-openapi.yml
- filename: fnlowl-com-settings-api-openapi.yml
  format: yaml
  label: FnlOwl Settings API
  slug: fnlowl-com-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fnlowl-com/openapi/fnlowl-com-settings-api-openapi.yml
- filename: fnlowl-com-signin-api-openapi.yml
  format: yaml
  label: FnlOwl Signin API
  slug: fnlowl-com-signin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fnlowl-com/openapi/fnlowl-com-signin-api-openapi.yml
- filename: fnlowl-com-transactional-api-openapi.yml
  format: yaml
  label: FnlOwl Transactional API
  slug: fnlowl-com-transactional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fnlowl-com/openapi/fnlowl-com-transactional-api-openapi.yml
- filename: fnlowl-com-widgets-api-openapi.yml
  format: yaml
  label: FnlOwl Widgets API
  slug: fnlowl-com-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fnlowl-com/openapi/fnlowl-com-widgets-api-openapi.yml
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
  domain: fnlowl.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 08:54:52 2027 GMT
  host: fnlowl.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 16:35:43 2027 GMT
  host: api.fnlowl.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FnlOwl Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FnlOwl, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FnlOwl
provider_slug: fnlowl-com
slug: fnlowl-com-domain-security
source_filename: fnlowl-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fnlowl.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 08:54:52 2027 GMT\n  hsts: false\n- host: api.fnlowl.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 16:35:43 2027 GMT\n  hsts: null\ndomains:\n- domain: fnlowl.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fnlowl-com/security/fnlowl-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Lead Capture
- Email Automation
- Software-as-a-Service
- Marketing Tools
- Small Business
---
