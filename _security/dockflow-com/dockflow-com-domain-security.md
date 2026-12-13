---
api_specs:
- filename: dockflow-com-v3document-api-openapi.yml
  format: yaml
  label: Dockflow Documents API
  slug: dockflow-com-v3document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-v3document-api-openapi.yml
- filename: dockflow-com-v3downstream-api-openapi.yml
  format: yaml
  label: Dockflow Tradeflows API
  slug: dockflow-com-v3downstream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-v3downstream-api-openapi.yml
- filename: dockflow-com-v3upstream-api-openapi.yml
  format: yaml
  label: Dockflow Upstream API
  slug: dockflow-com-v3upstream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-v3upstream-api-openapi.yml
- filename: dockflow-com-widgetsearch-api-openapi.yml
  format: yaml
  label: Dockflow Widget API
  slug: dockflow-com-widgetsearch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dockflow-com/openapi/dockflow-com-widgetsearch-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: true
  domain: dockflow.com
  spf: true
hosts:
- cert_expires: Jan 29 18:00:33 2027 GMT
  host: dockflow.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 18 14:57:41 2027 GMT
  host: api.dockflow.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  3 16:29:39 2027 GMT
  host: uat.dockflow.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dockflow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dockflow, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Dockflow
provider_slug: dockflow-com
slug: dockflow-com-domain-security
source_filename: dockflow-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dockflow.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 18:00:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.dockflow.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 14:57:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: uat.dockflow.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 16:29:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: dockflow.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dockflow-com/security/dockflow-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Shipping
- Logistics
- Container Tracking
- Freight Forwarding
- Supply Chain
---
