---
api_specs:
- filename: superlinked-data-loader-api-openapi.yml
  format: yaml
  label: Superlinked Data Loader API
  slug: superlinked-data-loader-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superlinked/openapi/superlinked-data-loader-api-openapi.yml
- filename: superlinked-ingestion-api-openapi.yml
  format: yaml
  label: Superlinked Ingestion API
  slug: superlinked-ingestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superlinked/openapi/superlinked-ingestion-api-openapi.yml
- filename: superlinked-query-api-openapi.yml
  format: yaml
  label: Superlinked Query API
  slug: superlinked-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superlinked/openapi/superlinked-query-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: superlinked.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:infrastructure-staff@python.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: pypi.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 18:57:59 2027 GMT
  host: superlinked.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jul  2 03:38:57 2027 GMT
  host: pypi.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 15:49:19 2027 GMT
  host: www.superlinked.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Superlinked Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Superlinked, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Superlinked
provider_slug: superlinked
slug: superlinked-domain-security
source_filename: superlinked-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: superlinked.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 18:57:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: pypi.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  2 03:38:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.superlinked.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 15:49:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: superlinked.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: pypi.org\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:infrastructure-staff@python.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/superlinked/security/superlinked-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Vectors
- Embeddings
- Vector Search
- Retrieval
- Recommendations
- RAG
---
