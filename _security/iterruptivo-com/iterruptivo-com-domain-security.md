---
api_specs:
- filename: iterruptivo-com-admin-api-openapi.yml
  format: yaml
  label: ITERRUPTIVO Admin API
  slug: iterruptivo-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterruptivo-com/openapi/iterruptivo-com-admin-api-openapi.yml
- filename: iterruptivo-com-articles-api-openapi.yml
  format: yaml
  label: ITERRUPTIVO Articles API
  slug: iterruptivo-com-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterruptivo-com/openapi/iterruptivo-com-articles-api-openapi.yml
- filename: iterruptivo-com-auth-api-openapi.yml
  format: yaml
  label: ITERRUPTIVO Auth API
  slug: iterruptivo-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterruptivo-com/openapi/iterruptivo-com-auth-api-openapi.yml
- filename: iterruptivo-com-contact-api-openapi.yml
  format: yaml
  label: ITERRUPTIVO Contact API
  slug: iterruptivo-com-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterruptivo-com/openapi/iterruptivo-com-contact-api-openapi.yml
- filename: iterruptivo-com-events-api-openapi.yml
  format: yaml
  label: ITERRUPTIVO Events API
  slug: iterruptivo-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterruptivo-com/openapi/iterruptivo-com-events-api-openapi.yml
- filename: iterruptivo-com-health-api-openapi.yml
  format: yaml
  label: ITERRUPTIVO Health API
  slug: iterruptivo-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterruptivo-com/openapi/iterruptivo-com-health-api-openapi.yml
- filename: iterruptivo-com-newsletter-api-openapi.yml
  format: yaml
  label: ITERRUPTIVO Newsletter API
  slug: iterruptivo-com-newsletter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterruptivo-com/openapi/iterruptivo-com-newsletter-api-openapi.yml
- filename: iterruptivo-com-users-api-openapi.yml
  format: yaml
  label: ITERRUPTIVO Users API
  slug: iterruptivo-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iterruptivo-com/openapi/iterruptivo-com-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: iterruptivo.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 10:22:16 2027 GMT
  host: iterruptivo.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 18:53:32 2027 GMT
  host: api.iterruptivo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ITERRUPTIVO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ITERRUPTIVO, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ITERRUPTIVO
provider_slug: iterruptivo-com
slug: iterruptivo-com-domain-security
source_filename: iterruptivo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: iterruptivo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 10:22:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.iterruptivo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 18:53:32 2027 GMT\n  hsts: null\ndomains:\n- domain: iterruptivo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/iterruptivo-com/security/iterruptivo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI-First
- Software Factory
- Enterprise Software
- EdTech
- Cybersecurity
---
