---
api_specs:
- filename: lens-patents-api-openapi.yml
  format: yaml
  label: Lens Patents API
  slug: lens-patents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lens/openapi/lens-patents-api-openapi.yml
- filename: lens-scholarly-api-openapi.yml
  format: yaml
  label: Lens Scholarly API
  slug: lens-scholarly-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lens/openapi/lens-scholarly-api-openapi.yml
- filename: lens-bulk-api-openapi.yml
  format: yaml
  label: Lens Bulk API
  slug: lens-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lens/openapi/lens-bulk-api-openapi.yml
- filename: lens-collections-api-openapi.yml
  format: yaml
  label: Lens Collections API
  slug: lens-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lens/openapi/lens-collections-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lens.org
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 17 23:59:59 2027 GMT
  host: www.lens.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 26 22:00:49 2027 GMT
  host: docs.api.lens.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: api.lens.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lens Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lens, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Lens
provider_slug: lens
slug: lens-domain-security
source_filename: lens-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lens.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 17 23:59:59 2027 GMT\n  hsts: null\n- host: docs.api.lens.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 22:00:49 2027 GMT\n  hsts: false\n- host: api.lens.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: lens.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/lens/security/lens-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Scholarly
- Patents
- Research
- Science
- Open Data
---
