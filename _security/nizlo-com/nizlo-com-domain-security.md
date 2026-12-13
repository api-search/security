---
api_specs:
- filename: nizlo-com-alerts-api-openapi.yml
  format: yaml
  label: Nizlo Alerts API
  slug: nizlo-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nizlo-com/openapi/nizlo-com-alerts-api-openapi.yml
- filename: nizlo-com-customers-api-openapi.yml
  format: yaml
  label: Nizlo Customers API
  slug: nizlo-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nizlo-com/openapi/nizlo-com-customers-api-openapi.yml
- filename: nizlo-com-devices-api-openapi.yml
  format: yaml
  label: Nizlo Devices API
  slug: nizlo-com-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nizlo-com/openapi/nizlo-com-devices-api-openapi.yml
- filename: nizlo-com-identity-api-openapi.yml
  format: yaml
  label: Nizlo Identity API
  slug: nizlo-com-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nizlo-com/openapi/nizlo-com-identity-api-openapi.yml
- filename: nizlo-com-public-api-openapi.yml
  format: yaml
  label: Nizlo Public API
  slug: nizlo-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nizlo-com/openapi/nizlo-com-public-api-openapi.yml
- filename: nizlo-com-sites-api-openapi.yml
  format: yaml
  label: Nizlo Sites API
  slug: nizlo-com-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nizlo-com/openapi/nizlo-com-sites-api-openapi.yml
- filename: nizlo-com-nizlo-rmm-api-openapi.yml
  format: yaml
  label: Nizlo Public API
  slug: nizlo-com-nizlo-rmm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nizlo-com/openapi/nizlo-com-nizlo-rmm-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: nizlo.com
  spf: true
hosts:
- cert_expires: Mar  4 13:09:35 2027 GMT
  host: nizlo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  4 13:07:14 2027 GMT
  host: app.nizlo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nizlo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nizlo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nizlo
provider_slug: nizlo-com
slug: nizlo-com-domain-security
source_filename: nizlo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nizlo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 13:09:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.nizlo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 13:07:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nizlo.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nizlo-com/security/nizlo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- RMM
- Remote Monitoring
- MSP
- Windows
---
