---
api_specs:
- filename: signals-analytics-api-openapi.yml
  format: yaml
  label: Signals Analytics API
  slug: signals-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-analytics-api-openapi.yml
- filename: signals-campaigns-api-openapi.yml
  format: yaml
  label: Signals Campaigns API
  slug: signals-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-campaigns-api-openapi.yml
- filename: signals-catalog-api-openapi.yml
  format: yaml
  label: Signals Catalog API
  slug: signals-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-catalog-api-openapi.yml
- filename: signals-connections-api-openapi.yml
  format: yaml
  label: Signals Connections API
  slug: signals-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-connections-api-openapi.yml
- filename: signals-conversations-api-openapi.yml
  format: yaml
  label: Signals Conversations API
  slug: signals-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-conversations-api-openapi.yml
- filename: signals-customers-api-openapi.yml
  format: yaml
  label: Signals Customers API
  slug: signals-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-customers-api-openapi.yml
- filename: signals-orders-api-openapi.yml
  format: yaml
  label: Signals Orders API
  slug: signals-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-orders-api-openapi.yml
- filename: signals-organization-and-agent-settings-api-openapi.yml
  format: yaml
  label: Signals Organization and agent settings API
  slug: signals-organization-and-agent-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-organization-and-agent-settings-api-openapi.yml
- filename: signals-phone-lines-api-openapi.yml
  format: yaml
  label: Signals Phone lines API
  slug: signals-phone-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-phone-lines-api-openapi.yml
- filename: signals-returns-api-openapi.yml
  format: yaml
  label: Signals Returns API
  slug: signals-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-returns-api-openapi.yml
- filename: signals-settings-api-openapi.yml
  format: yaml
  label: Signals Settings API
  slug: signals-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-settings-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: returnsignals.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 04:25:01 2027 GMT
  host: www.returnsignals.com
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
name: Signals Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Signals, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Signals
provider_slug: signals
slug: signals-domain-security
source_filename: signals-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.returnsignals.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 04:25:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: returnsignals.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/signals/security/signals-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- E-Commerce
- Customer Experience
- Messaging
- Returns
- Conversational AI
- Analytics
- Shopify
---
