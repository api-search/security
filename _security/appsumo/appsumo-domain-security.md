---
api_specs:
- filename: appsumo-licenses-api-openapi.yml
  format: yaml
  label: AppSumo Licenses API
  slug: appsumo-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsumo/openapi/appsumo-licenses-api-openapi.yml
- filename: appsumo-profile-api-openapi.yml
  format: yaml
  label: AppSumo Profile API
  slug: appsumo-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appsumo/openapi/appsumo-profile-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: appsumo.com
  spf: true
hosts:
- cert_expires: Feb  5 03:02:45 2027 GMT
  host: appsumo.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun 16 00:51:34 2027 GMT
  host: docs.licensing.appsumo.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AppSumo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AppSumo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AppSumo
provider_slug: appsumo
slug: appsumo-domain-security
source_filename: appsumo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: appsumo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 03:02:45 2027 GMT\n  hsts: false\n- host: docs.licensing.appsumo.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 16 00:51:34 2027 GMT\n  hsts: false\ndomains:\n- domain: appsumo.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/appsumo/security/appsumo-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Marketplace
- Software-as-a-Service
- Software Deals
- E-Commerce
- SaaS Marketplace
---
