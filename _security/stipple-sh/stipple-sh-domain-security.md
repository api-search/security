---
api_specs:
- filename: stipple-sh-agent-card-json-api-openapi.yml
  format: yaml
  label: stipple-sh Agent Card.json API
  slug: stipple-sh-agent-card-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-agent-card-json-api-openapi.yml
- filename: stipple-sh-agent-json-api-openapi.yml
  format: yaml
  label: stipple-sh Agent.json API
  slug: stipple-sh-agent-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-agent-json-api-openapi.yml
- filename: stipple-sh-agents-md-api-openapi.yml
  format: yaml
  label: stipple-sh Agents.md API
  slug: stipple-sh-agents-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-agents-md-api-openapi.yml
- filename: stipple-sh-auth-api-openapi.yml
  format: yaml
  label: stipple-sh Auth API
  slug: stipple-sh-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-auth-api-openapi.yml
- filename: stipple-sh-bids-api-openapi.yml
  format: yaml
  label: stipple-sh Bids API
  slug: stipple-sh-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-bids-api-openapi.yml
- filename: stipple-sh-companies-api-openapi.yml
  format: yaml
  label: stipple-sh Companies API
  slug: stipple-sh-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-companies-api-openapi.yml
- filename: stipple-sh-health-api-openapi.yml
  format: yaml
  label: stipple-sh Health API
  slug: stipple-sh-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-health-api-openapi.yml
- filename: stipple-sh-healthz-api-openapi.yml
  format: yaml
  label: stipple-sh Healthz API
  slug: stipple-sh-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-healthz-api-openapi.yml
- filename: stipple-sh-keys-usage-api-openapi.yml
  format: yaml
  label: stipple-sh Keys & usage API
  slug: stipple-sh-keys-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-keys-usage-api-openapi.yml
- filename: stipple-sh-livez-api-openapi.yml
  format: yaml
  label: stipple-sh Livez API
  slug: stipple-sh-livez-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-livez-api-openapi.yml
- filename: stipple-sh-llms-txt-api-openapi.yml
  format: yaml
  label: stipple-sh Llms.txt API
  slug: stipple-sh-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-llms-txt-api-openapi.yml
- filename: stipple-sh-meta-api-openapi.yml
  format: yaml
  label: stipple-sh Meta API
  slug: stipple-sh-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-meta-api-openapi.yml
- filename: stipple-sh-orgs-api-openapi.yml
  format: yaml
  label: stipple-sh Orgs API
  slug: stipple-sh-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-orgs-api-openapi.yml
- filename: stipple-sh-tenders-api-openapi.yml
  format: yaml
  label: stipple-sh Tenders API
  slug: stipple-sh-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-tenders-api-openapi.yml
- filename: stipple-sh-well-known-api-openapi.yml
  format: yaml
  label: stipple-sh .well Known API
  slug: stipple-sh-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stipple-sh/openapi/stipple-sh-well-known-api-openapi.yml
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
  domain: stipple.sh
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 15:47:03 2027 GMT
  host: stipple.sh
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 07:06:05 2027 GMT
  host: www.stipple.sh
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: stipple-sh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for stipple-sh, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: stipple-sh
provider_slug: stipple-sh
slug: stipple-sh-domain-security
source_filename: stipple-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stipple.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 15:47:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.stipple.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 07:06:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stipple.sh\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stipple-sh/security/stipple-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Government
- Procurement
- Tenders
- Australia
- Grants
---
