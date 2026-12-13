---
api_specs:
- filename: applied-materials-equipment-api-openapi.yml
  format: yaml
  label: Applied Materials Equipment API
  slug: applied-materials-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applied-materials/openapi/applied-materials-equipment-api-openapi.yml
- filename: applied-materials-maintenance-api-openapi.yml
  format: yaml
  label: Applied Materials Maintenance API
  slug: applied-materials-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applied-materials/openapi/applied-materials-maintenance-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: true
  domain: appliedsmartfactory.com
  spf: true
- caa:
  - 0 issue "sectigo.com"
  - 0 iodef "mailto:dnsadmin@amat.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: true
  domain: appliedmaterials.com
  spf: true
hosts:
- cert_expires: Mar  3 20:08:07 2027 GMT
  host: appliedsmartfactory.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 29 23:59:59 2027 GMT
  host: www.appliedmaterials.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- host: api.applied-materials.com
  https: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Applied Materials Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Applied Materials, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Applied Materials
provider_slug: applied-materials
slug: applied-materials-domain-security
source_filename: applied-materials-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: appliedsmartfactory.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 20:08:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.appliedmaterials.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 29 23:59:59 2027 GMT\n  hsts: null\n- host: api.applied-materials.com\n  https: false\ndomains:\n- domain: appliedsmartfactory.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n- domain: appliedmaterials.com\n  dnssec: true\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 iodef \"mailto:dnsadmin@amat.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/applied-materials/security/applied-materials-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Semiconductors
- Manufacturing
- Equipment
- Fab Operations
- Materials Engineering
- Fortune 500
---
