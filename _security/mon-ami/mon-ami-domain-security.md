---
api_specs:
- filename: mon-ami-care-plans-api-openapi.yml
  format: yaml
  label: Mon Ami Care Plans API
  slug: mon-ami-care-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-care-plans-api-openapi.yml
- filename: mon-ami-client-calls-api-openapi.yml
  format: yaml
  label: Mon Ami Client Calls API
  slug: mon-ami-client-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-client-calls-api-openapi.yml
- filename: mon-ami-clients-api-openapi.yml
  format: yaml
  label: Mon Ami Clients API
  slug: mon-ami-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-clients-api-openapi.yml
- filename: mon-ami-copays-api-openapi.yml
  format: yaml
  label: Mon Ami Copays API
  slug: mon-ami-copays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-copays-api-openapi.yml
- filename: mon-ami-documents-api-openapi.yml
  format: yaml
  label: Mon Ami Documents API
  slug: mon-ami-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-documents-api-openapi.yml
- filename: mon-ami-funding-sources-api-openapi.yml
  format: yaml
  label: Mon Ami Funding Sources API
  slug: mon-ami-funding-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-funding-sources-api-openapi.yml
- filename: mon-ami-languages-api-openapi.yml
  format: yaml
  label: Mon Ami Languages API
  slug: mon-ami-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-languages-api-openapi.yml
- filename: mon-ami-people-api-openapi.yml
  format: yaml
  label: Mon Ami People API
  slug: mon-ami-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-people-api-openapi.yml
- filename: mon-ami-programs-api-openapi.yml
  format: yaml
  label: Mon Ami Programs API
  slug: mon-ami-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-programs-api-openapi.yml
- filename: mon-ami-provider-referrals-api-openapi.yml
  format: yaml
  label: Mon Ami Provider Referrals API
  slug: mon-ami-provider-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-provider-referrals-api-openapi.yml
- filename: mon-ami-providers-api-openapi.yml
  format: yaml
  label: Mon Ami Providers API
  slug: mon-ami-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-providers-api-openapi.yml
- filename: mon-ami-services-api-openapi.yml
  format: yaml
  label: Mon Ami Services API
  slug: mon-ami-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-services-api-openapi.yml
- filename: mon-ami-sites-api-openapi.yml
  format: yaml
  label: Mon Ami Sites API
  slug: mon-ami-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-sites-api-openapi.yml
- filename: mon-ami-tasks-api-openapi.yml
  format: yaml
  label: Mon Ami Tasks API
  slug: mon-ami-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-tasks-api-openapi.yml
- filename: mon-ami-visits-api-openapi.yml
  format: yaml
  label: Mon Ami Visits API
  slug: mon-ami-visits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-visits-api-openapi.yml
- filename: mon-ami-volunteers-api-openapi.yml
  format: yaml
  label: Mon Ami Volunteers API
  slug: mon-ami-volunteers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-volunteers-api-openapi.yml
- filename: mon-ami-webhooks-api-openapi.yml
  format: yaml
  label: Mon Ami Webhooks API
  slug: mon-ami-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mon-ami/openapi/mon-ami-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com.com"
  - 0 issue "awstrust.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: monami.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: May  9 23:59:59 2027 GMT
  host: www.monami.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 05:06:16 2027 GMT
  host: docs.monami.io
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  9 23:59:59 2027 GMT
  host: app.monami.io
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
name: Mon Ami Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mon Ami, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Mon Ami
provider_slug: mon-ami
slug: mon-ami-domain-security
source_filename: mon-ami-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.monami.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  9 23:59:59 2027 GMT\n  hsts: false\n- host: docs.monami.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 05:06:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: app.monami.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: monami.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx:\
  \ 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mon-ami/security/mon-ami-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Aging Services
- Disability Services
- Case Management
- Care Coordination
- FHIR
- HIPAA
---
