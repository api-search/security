---
api_specs:
- filename: justidea-agency-agents-api-openapi.yml
  format: yaml
  label: JustIdea Agents API
  slug: justidea-agency-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justidea-agency/openapi/justidea-agency-agents-api-openapi.yml
- filename: justidea-agency-contact-api-openapi.yml
  format: yaml
  label: JustIdea Contact API
  slug: justidea-agency-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justidea-agency/openapi/justidea-agency-contact-api-openapi.yml
- filename: justidea-agency-content-api-openapi.yml
  format: yaml
  label: JustIdea Content API
  slug: justidea-agency-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justidea-agency/openapi/justidea-agency-content-api-openapi.yml
- filename: justidea-agency-meta-api-openapi.yml
  format: yaml
  label: JustIdea Meta API
  slug: justidea-agency-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justidea-agency/openapi/justidea-agency-meta-api-openapi.yml
- filename: justidea-agency-offer-api-openapi.yml
  format: yaml
  label: JustIdea Offer API
  slug: justidea-agency-offer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/justidea-agency/openapi/justidea-agency-offer-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: justidea.agency
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - openai
hosts:
- cert_expires: Feb 11 18:09:26 2027 GMT
  host: justidea.agency
  hsts: true
  hsts_max_age: 604800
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: JustIdea Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for JustIdea, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: JustIdea
provider_slug: justidea-agency
slug: justidea-agency-domain-security
source_filename: justidea-agency-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: justidea.agency\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 18:09:26 2027 GMT\n  hsts: true\n  hsts_max_age: 604800\ndomains:\n- domain: justidea.agency\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/justidea-agency/security/justidea-agency-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- E-Commerce
- Agency
- Poland
- PrestaShop
- WooCommerce
---
