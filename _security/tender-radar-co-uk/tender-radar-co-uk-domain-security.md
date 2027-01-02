---
api_specs:
- filename: tender-radar-co-uk-buyers-api-openapi.yml
  format: yaml
  label: Tender Radar Buyers API
  slug: tender-radar-co-uk-buyers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tender-radar-co-uk/openapi/tender-radar-co-uk-buyers-api-openapi.yml
- filename: tender-radar-co-uk-contracts-api-openapi.yml
  format: yaml
  label: Tender Radar Contracts API
  slug: tender-radar-co-uk-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tender-radar-co-uk/openapi/tender-radar-co-uk-contracts-api-openapi.yml
- filename: tender-radar-co-uk-matches-api-openapi.yml
  format: yaml
  label: Tender Radar Matches API
  slug: tender-radar-co-uk-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tender-radar-co-uk/openapi/tender-radar-co-uk-matches-api-openapi.yml
- filename: tender-radar-co-uk-renewals-api-openapi.yml
  format: yaml
  label: Tender Radar Renewals API
  slug: tender-radar-co-uk-renewals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tender-radar-co-uk/openapi/tender-radar-co-uk-renewals-api-openapi.yml
- filename: tender-radar-co-uk-suppliers-api-openapi.yml
  format: yaml
  label: Tender Radar Suppliers API
  slug: tender-radar-co-uk-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tender-radar-co-uk/openapi/tender-radar-co-uk-suppliers-api-openapi.yml
- filename: tender-radar-co-uk-tenders-api-openapi.yml
  format: yaml
  label: Tender Radar Tenders API
  slug: tender-radar-co-uk-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tender-radar-co-uk/openapi/tender-radar-co-uk-tenders-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tender-radar.co.uk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 06:41:38 2027 GMT
  host: tender-radar.co.uk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tender Radar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tender Radar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tender Radar
provider_slug: tender-radar-co-uk
slug: tender-radar-co-uk-domain-security
source_filename: tender-radar-co-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tender-radar.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 06:41:38 2027 GMT\n  hsts: false\ndomains:\n- domain: tender-radar.co.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tender-radar-co-uk/security/tender-radar-co-uk-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Public Sector
- Procurement
- Data Aggregation
- United Kingdom
---
