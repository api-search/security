---
api_specs:
- filename: profound-agents-api-openapi.yml
  format: yaml
  label: Profound Agents API
  slug: profound-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/profound/openapi/profound-agents-api-openapi.yml
- filename: profound-beta-api-openapi.yml
  format: yaml
  label: Profound Beta API
  slug: profound-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/profound/openapi/profound-beta-api-openapi.yml
- filename: profound-bot-traffic-reports-api-openapi.yml
  format: yaml
  label: Profound Bot Traffic Reports API
  slug: profound-bot-traffic-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/profound/openapi/profound-bot-traffic-reports-api-openapi.yml
- filename: profound-categories-api-openapi.yml
  format: yaml
  label: Profound Categories API
  slug: profound-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/profound/openapi/profound-categories-api-openapi.yml
- filename: profound-content-api-openapi.yml
  format: yaml
  label: Profound Content API
  slug: profound-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/profound/openapi/profound-content-api-openapi.yml
- filename: profound-content-optimization-api-openapi.yml
  format: yaml
  label: Profound Content optimization API
  slug: profound-content-optimization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/profound/openapi/profound-content-optimization-api-openapi.yml
- filename: profound-documents-api-openapi.yml
  format: yaml
  label: Profound Documents API
  slug: profound-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/profound/openapi/profound-documents-api-openapi.yml
- filename: profound-human-referrals-api-openapi.yml
  format: yaml
  label: Profound Human Referrals API
  slug: profound-human-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/profound/openapi/profound-human-referrals-api-openapi.yml
- filename: profound-integrations-api-openapi.yml
  format: yaml
  label: Profound Integrations API
  slug: profound-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/profound/openapi/profound-integrations-api-openapi.yml
- filename: profound-knowledge-bases-api-openapi.yml
  format: yaml
  label: Profound Knowledge bases API
  slug: profound-knowledge-bases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/profound/openapi/profound-knowledge-bases-api-openapi.yml
- filename: profound-openai-ads-api-openapi.yml
  format: yaml
  label: Profound OpenAI Ads API
  slug: profound-openai-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/profound/openapi/profound-openai-ads-api-openapi.yml
- filename: profound-organization-api-openapi.yml
  format: yaml
  label: Profound Organization API
  slug: profound-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/profound/openapi/profound-organization-api-openapi.yml
- filename: profound-projects-api-openapi.yml
  format: yaml
  label: Profound Projects API
  slug: profound-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/profound/openapi/profound-projects-api-openapi.yml
- filename: profound-prompts-api-openapi.yml
  format: yaml
  label: Profound Prompts API
  slug: profound-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/profound/openapi/profound-prompts-api-openapi.yml
- filename: profound-reports-api-openapi.yml
  format: yaml
  label: Profound Reports API
  slug: profound-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/profound/openapi/profound-reports-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: tryprofound.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - atlassian
  - docusign
  - google
  - hubspot
  - microsoft
  - slack
  - stripe
hosts:
- cert_expires: Jun 16 23:59:59 2027 GMT
  host: www.tryprofound.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 27 02:20:35 2027 GMT
  host: docs.tryprofound.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 24 02:01:39 2027 GMT
  host: artemis.api.tryprofound.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Profound Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Profound, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Profound
provider_slug: profound
slug: profound-domain-security
source_filename: profound-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tryprofound.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.tryprofound.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 02:20:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: artemis.api.tryprofound.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 02:01:39 2027 GMT\n  hsts: null\ndomains:\n- domain: tryprofound.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"\
  digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - slack\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/profound/security/profound-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Answer Engine Optimization
- AI Search
- Generative Engine Optimization
- Marketing
- Analytics
- Agent Analytics
- Brand Visibility
- Citations
- MCP
- A2A
---
