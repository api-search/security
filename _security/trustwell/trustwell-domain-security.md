---
api_specs:
- filename: trustwell-compliance-api-openapi.yml
  format: yaml
  label: Trustwell Compliance API
  slug: trustwell-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustwell/openapi/trustwell-compliance-api-openapi.yml
- filename: trustwell-products-api-openapi.yml
  format: yaml
  label: Trustwell Products API
  slug: trustwell-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustwell/openapi/trustwell-products-api-openapi.yml
- filename: trustwell-quality-api-openapi.yml
  format: yaml
  label: Trustwell Quality API
  slug: trustwell-quality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustwell/openapi/trustwell-quality-api-openapi.yml
- filename: trustwell-recalls-api-openapi.yml
  format: yaml
  label: Trustwell Recalls API
  slug: trustwell-recalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustwell/openapi/trustwell-recalls-api-openapi.yml
- filename: trustwell-suppliers-api-openapi.yml
  format: yaml
  label: Trustwell Suppliers API
  slug: trustwell-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustwell/openapi/trustwell-suppliers-api-openapi.yml
- filename: trustwell-traceability-api-openapi.yml
  format: yaml
  label: Trustwell Traceability API
  slug: trustwell-traceability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustwell/openapi/trustwell-traceability-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: true
  domain: trustwell.com
  spf: true
hosts:
- cert_expires: Jan 21 10:10:00 2027 GMT
  host: www.trustwell.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 27 23:59:59 2027 GMT
  host: docs.trustwell.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan  8 14:15:41 2027 GMT
  host: api.trustwell.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Trustwell Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trustwell, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Trustwell
provider_slug: trustwell
slug: trustwell-domain-security
source_filename: trustwell-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trustwell.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 10:10:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.trustwell.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 27 23:59:59 2027 GMT\n  hsts: false\n- host: api.trustwell.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 14:15:41 2027 GMT\n  hsts: null\ndomains:\n- domain: trustwell.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trustwell/security/trustwell-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Food Industry
- Food Safety
- Nutrition
- Supply Chain
- Food Labeling
- Traceability
- Compliance
- Food Technology
- Quality Management
- Recall
- Artificial Intelligence
---
