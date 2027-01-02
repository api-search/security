---
api_specs:
- filename: signo-fi-account-api-openapi.yml
  format: yaml
  label: Signo Account API
  slug: signo-fi-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-account-api-openapi.yml
- filename: signo-fi-agents-api-openapi.yml
  format: yaml
  label: Signo Agents API
  slug: signo-fi-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-agents-api-openapi.yml
- filename: signo-fi-create-an-agent-api-openapi.yml
  format: yaml
  label: Signo Create an agent API
  slug: signo-fi-create-an-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-create-an-agent-api-openapi.yml
- filename: signo-fi-execution-api-openapi.yml
  format: yaml
  label: Signo Execution API
  slug: signo-fi-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-execution-api-openapi.yml
- filename: signo-fi-partner-surfaces-api-openapi.yml
  format: yaml
  label: Signo Partner surfaces API
  slug: signo-fi-partner-surfaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-partner-surfaces-api-openapi.yml
- filename: signo-fi-planning-api-openapi.yml
  format: yaml
  label: Signo Planning API
  slug: signo-fi-planning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-planning-api-openapi.yml
- filename: signo-fi-positions-api-openapi.yml
  format: yaml
  label: Signo Positions API
  slug: signo-fi-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-positions-api-openapi.yml
- filename: signo-fi-shield-api-openapi.yml
  format: yaml
  label: Signo Shield API
  slug: signo-fi-shield-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-shield-api-openapi.yml
- filename: signo-fi-telegram-api-openapi.yml
  format: yaml
  label: Signo Telegram API
  slug: signo-fi-telegram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-telegram-api-openapi.yml
- filename: signo-fi-webhook-delivery-api-openapi.yml
  format: yaml
  label: Signo Webhook delivery API
  slug: signo-fi-webhook-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signo-fi/openapi/signo-fi-webhook-delivery-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: signo.fi
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 13:54:16 2027 GMT
  host: signo.fi
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 16:01:42 2027 GMT
  host: docs.signo.fi
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 16:01:42 2027 GMT
  host: app.signo.fi
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Signo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Signo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Signo
provider_slug: signo-fi
slug: signo-fi-domain-security
source_filename: signo-fi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: signo.fi\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 13:54:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.signo.fi\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 16:01:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.signo.fi\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 16:01:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: signo.fi\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signo-fi/security/signo-fi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- DeFi
- Artificial Intelligence
- Monitoring
- Automation
- Finance
---
