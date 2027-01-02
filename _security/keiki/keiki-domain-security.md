---
api_specs:
- filename: keiki-anthropic-compatibility-api-openapi.yml
  format: yaml
  label: Keiki Anthropic compatibility API
  slug: keiki-anthropic-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keiki/openapi/keiki-anthropic-compatibility-api-openapi.yml
- filename: keiki-developer-api-openapi.yml
  format: yaml
  label: Keiki Developer API
  slug: keiki-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keiki/openapi/keiki-developer-api-openapi.yml
- filename: keiki-messaging-api-openapi.yml
  format: yaml
  label: Keiki Messaging API
  slug: keiki-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keiki/openapi/keiki-messaging-api-openapi.yml
- filename: keiki-openai-compatibility-api-openapi.yml
  format: yaml
  label: Keiki OpenAI compatibility API
  slug: keiki-openai-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keiki/openapi/keiki-openai-compatibility-api-openapi.yml
- filename: keiki-partner-deployments-api-openapi.yml
  format: yaml
  label: Keiki Partner deployments API
  slug: keiki-partner-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keiki/openapi/keiki-partner-deployments-api-openapi.yml
- filename: keiki-skills-api-openapi.yml
  format: yaml
  label: Keiki Skills API
  slug: keiki-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keiki/openapi/keiki-skills-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: onkeiki.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May  7 23:59:59 2027 GMT
  host: onkeiki.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Keiki Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Keiki, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Keiki
provider_slug: keiki
slug: keiki-domain-security
source_filename: keiki-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: onkeiki.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: onkeiki.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/keiki/security/keiki-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Messaging
- Agents
- Automation
- Payments
- iOS
---
