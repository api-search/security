---
api_specs:
- filename: phraseanet-account-api-openapi.yml
  format: yaml
  label: Phraseanet Account API
  slug: phraseanet-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phraseanet/openapi/phraseanet-account-api-openapi.yml
- filename: phraseanet-baskets-api-openapi.yml
  format: yaml
  label: Phraseanet Baskets API
  slug: phraseanet-baskets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phraseanet/openapi/phraseanet-baskets-api-openapi.yml
- filename: phraseanet-databoxes-api-openapi.yml
  format: yaml
  label: Phraseanet Databoxes API
  slug: phraseanet-databoxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phraseanet/openapi/phraseanet-databoxes-api-openapi.yml
- filename: phraseanet-feeds-api-openapi.yml
  format: yaml
  label: Phraseanet Feeds API
  slug: phraseanet-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phraseanet/openapi/phraseanet-feeds-api-openapi.yml
- filename: phraseanet-metadata-api-openapi.yml
  format: yaml
  label: Phraseanet Metadata API
  slug: phraseanet-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phraseanet/openapi/phraseanet-metadata-api-openapi.yml
- filename: phraseanet-quarantine-api-openapi.yml
  format: yaml
  label: Phraseanet Quarantine API
  slug: phraseanet-quarantine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phraseanet/openapi/phraseanet-quarantine-api-openapi.yml
- filename: phraseanet-records-api-openapi.yml
  format: yaml
  label: Phraseanet Records API
  slug: phraseanet-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phraseanet/openapi/phraseanet-records-api-openapi.yml
- filename: phraseanet-search-api-openapi.yml
  format: yaml
  label: Phraseanet Search API
  slug: phraseanet-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phraseanet/openapi/phraseanet-search-api-openapi.yml
- filename: phraseanet-stories-api-openapi.yml
  format: yaml
  label: Phraseanet Stories API
  slug: phraseanet-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phraseanet/openapi/phraseanet-stories-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: phraseanet.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 08:51:21 2027 GMT
  host: www.phraseanet.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 14 07:47:34 2027 GMT
  host: docs.phraseanet.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Phraseanet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Phraseanet, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Phraseanet
provider_slug: phraseanet
slug: phraseanet-domain-security
source_filename: phraseanet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.phraseanet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 08:51:21 2027 GMT\n  hsts: false\n- host: docs.phraseanet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 14 07:47:34 2027 GMT\n  hsts: false\ndomains:\n- domain: phraseanet.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/phraseanet/security/phraseanet-domain-security.yml
summary_line: TLSv1.3
tags:
- Digital Asset Management
- Media
- Metadata
- Open Source
- Search
---
