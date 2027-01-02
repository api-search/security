---
api_specs:
- filename: director-of-national-intelligence-discovery-api-openapi.yml
  format: yaml
  label: Director of National Intelligence Discovery API
  slug: director-of-national-intelligence-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/director-of-national-intelligence/openapi/director-of-national-intelligence-discovery-api-openapi.yml
- filename: director-of-national-intelligence-media-api-openapi.yml
  format: yaml
  label: Director of National Intelligence Media API
  slug: director-of-national-intelligence-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/director-of-national-intelligence/openapi/director-of-national-intelligence-media-api-openapi.yml
- filename: director-of-national-intelligence-news-api-openapi.yml
  format: yaml
  label: Director of National Intelligence News API
  slug: director-of-national-intelligence-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/director-of-national-intelligence/openapi/director-of-national-intelligence-news-api-openapi.yml
- filename: director-of-national-intelligence-pages-api-openapi.yml
  format: yaml
  label: Director of National Intelligence Pages API
  slug: director-of-national-intelligence-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/director-of-national-intelligence/openapi/director-of-national-intelligence-pages-api-openapi.yml
- filename: director-of-national-intelligence-publications-api-openapi.yml
  format: yaml
  label: Director of National Intelligence Publications API
  slug: director-of-national-intelligence-publications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/director-of-national-intelligence/openapi/director-of-national-intelligence-publications-api-openapi.yml
- filename: director-of-national-intelligence-search-api-openapi.yml
  format: yaml
  label: Director of National Intelligence Search API
  slug: director-of-national-intelligence-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/director-of-national-intelligence/openapi/director-of-national-intelligence-search-api-openapi.yml
- filename: director-of-national-intelligence-taxonomy-api-openapi.yml
  format: yaml
  label: Director of National Intelligence Taxonomy API
  slug: director-of-national-intelligence-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/director-of-national-intelligence/openapi/director-of-national-intelligence-taxonomy-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: odni.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May  2 23:59:59 2027 GMT
  host: www.odni.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Director of National Intelligence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Director of National Intelligence, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Director of National Intelligence
provider_slug: director-of-national-intelligence
slug: director-of-national-intelligence-domain-security
source_filename: director-of-national-intelligence-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.odni.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: odni.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/director-of-national-intelligence/security/director-of-national-intelligence-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Federal Government
- Intelligence
- National Security
- Government
- Public Sector
- Transparency
- News
- Publications
---
