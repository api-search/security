---
api_specs:
- filename: sigma-aldrich-pricing-and-availability-api-openapi.yml
  format: yaml
  label: Sigma-Aldrich Pricing and Availability API
  slug: sigma-aldrich-pricing-and-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigma-aldrich/openapi/sigma-aldrich-pricing-and-availability-api-openapi.yml
- filename: sigma-aldrich-products-api-openapi.yml
  format: yaml
  label: Sigma-Aldrich Products API
  slug: sigma-aldrich-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigma-aldrich/openapi/sigma-aldrich-products-api-openapi.yml
- filename: sigma-aldrich-safety-data-sheets-api-openapi.yml
  format: yaml
  label: Sigma-Aldrich Safety Data Sheets API
  slug: sigma-aldrich-safety-data-sheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigma-aldrich/openapi/sigma-aldrich-safety-data-sheets-api-openapi.yml
- filename: sigma-aldrich-structures-api-openapi.yml
  format: yaml
  label: Sigma-Aldrich Structures API
  slug: sigma-aldrich-structures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigma-aldrich/openapi/sigma-aldrich-structures-api-openapi.yml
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
  domain: sigmaaldrich.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Feb 10 23:59:59 2027 GMT
  host: www.sigmaaldrich.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 23:59:59 2027 GMT
  host: api.sigmaaldrich.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sigma-Aldrich Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sigma-Aldrich, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sigma-Aldrich
provider_slug: sigma-aldrich
slug: sigma-aldrich-domain-security
source_filename: sigma-aldrich-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sigmaaldrich.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:59:59 2027 GMT\n  hsts: null\n- host: api.sigmaaldrich.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: sigmaaldrich.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - globalsign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sigma-aldrich/security/sigma-aldrich-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Life Sciences
- Chemistry
- Biochemistry
- Laboratory
- Research
- Chemical Catalog
---
