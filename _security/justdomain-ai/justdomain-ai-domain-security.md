---
api_specs:
- filename: justdomain-ai-attribution-api-openapi.yml
  format: yaml
  label: Just Domain Attribution API
  slug: justdomain-ai-attribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-attribution-api-openapi.yml
- filename: justdomain-ai-billing-api-openapi.yml
  format: yaml
  label: Just Domain Billing API
  slug: justdomain-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-billing-api-openapi.yml
- filename: justdomain-ai-buy-domain-api-openapi.yml
  format: yaml
  label: Just Domain Buy Domain API
  slug: justdomain-ai-buy-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-buy-domain-api-openapi.yml
- filename: justdomain-ai-email-verification-api-openapi.yml
  format: yaml
  label: Just Domain Email Verification API
  slug: justdomain-ai-email-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-email-verification-api-openapi.yml
- filename: justdomain-ai-healthz-api-openapi.yml
  format: yaml
  label: Just Domain Healthz API
  slug: justdomain-ai-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-healthz-api-openapi.yml
- filename: justdomain-ai-llms-txt-api-openapi.yml
  format: yaml
  label: Just Domain Llms.txt API
  slug: justdomain-ai-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-llms-txt-api-openapi.yml
- filename: justdomain-ai-orders-api-openapi.yml
  format: yaml
  label: Just Domain Orders API
  slug: justdomain-ai-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-orders-api-openapi.yml
- filename: justdomain-ai-readyz-api-openapi.yml
  format: yaml
  label: Just Domain Readyz API
  slug: justdomain-ai-readyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-readyz-api-openapi.yml
- filename: justdomain-ai-robots-txt-api-openapi.yml
  format: yaml
  label: Just Domain Robots.txt API
  slug: justdomain-ai-robots-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-robots-txt-api-openapi.yml
- filename: justdomain-ai-search-api-openapi.yml
  format: yaml
  label: Just Domain Search API
  slug: justdomain-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-search-api-openapi.yml
- filename: justdomain-ai-tlds-api-openapi.yml
  format: yaml
  label: Just Domain Tlds API
  slug: justdomain-ai-tlds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-tlds-api-openapi.yml
- filename: justdomain-ai-transfer-api-openapi.yml
  format: yaml
  label: Just Domain Transfer API
  slug: justdomain-ai-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-transfer-api-openapi.yml
- filename: justdomain-ai-transfer-in-api-openapi.yml
  format: yaml
  label: Just Domain Transfer In API
  slug: justdomain-ai-transfer-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-transfer-in-api-openapi.yml
- filename: justdomain-ai-well-known-api-openapi.yml
  format: yaml
  label: Just Domain .well Known API
  slug: justdomain-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justdomain-ai/openapi/justdomain-ai-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: justdomain.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 17 12:45:43 2027 GMT
  host: justdomain.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 08:10:37 2027 GMT
  host: mcp.justdomain.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Just Domain Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Just Domain, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Just Domain
provider_slug: justdomain-ai
slug: justdomain-ai-domain-security
source_filename: justdomain-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: justdomain.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 12:45:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.justdomain.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 08:10:37 2027 GMT\n  hsts: false\ndomains:\n- domain: justdomain.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/justdomain-ai/security/justdomain-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Domain
- Registrar
- Artificial Intelligence
- DNS
- WHOIS
---
