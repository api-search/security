---
api_specs:
- filename: themassprint-com-catalog-api-openapi.yml
  format: yaml
  label: themassprint-com Catalog API
  slug: themassprint-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/themassprint-com/openapi/themassprint-com-catalog-api-openapi.yml
- filename: themassprint-com-enterprise-api-openapi.yml
  format: yaml
  label: themassprint-com Enterprise API
  slug: themassprint-com-enterprise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/themassprint-com/openapi/themassprint-com-enterprise-api-openapi.yml
- filename: themassprint-com-health-api-openapi.yml
  format: yaml
  label: themassprint-com Health API
  slug: themassprint-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/themassprint-com/openapi/themassprint-com-health-api-openapi.yml
- filename: themassprint-com-orders-api-openapi.yml
  format: yaml
  label: themassprint-com Orders API
  slug: themassprint-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/themassprint-com/openapi/themassprint-com-orders-api-openapi.yml
- filename: themassprint-com-uploads-api-openapi.yml
  format: yaml
  label: themassprint-com Uploads API
  slug: themassprint-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/themassprint-com/openapi/themassprint-com-uploads-api-openapi.yml
- filename: themassprint-com-webhook-endpoints-api-openapi.yml
  format: yaml
  label: themassprint-com Webhook Endpoints API
  slug: themassprint-com-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/themassprint-com/openapi/themassprint-com-webhook-endpoints-api-openapi.yml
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
  domain: themassprint.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  3 17:56:55 2027 GMT
  host: themassprint.com
  hsts: false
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: themassprint-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for themassprint-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: themassprint-com
provider_slug: themassprint-com
slug: themassprint-com-domain-security
source_filename: themassprint-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: themassprint.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 17:56:55 2027 GMT\n  hsts: false\ndomains:\n- domain: themassprint.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/themassprint-com/security/themassprint-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Print on Demand
- AI Agents
- E-Commerce
- India
---
