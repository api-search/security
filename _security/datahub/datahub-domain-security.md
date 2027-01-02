---
api_specs:
- filename: datahub-actions-asyncapi.yml
  format: yaml
  label: DataHub Actions Framework
  slug: datahub-actions-framework
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/datahub/asyncapi/datahub-actions-asyncapi.yml
- filename: datahub-batch-api-openapi.yml
  format: yaml
  label: DataHub Batch API
  slug: datahub-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datahub/openapi/datahub-batch-api-openapi.yml
- filename: datahub-entities-api-openapi.yml
  format: yaml
  label: DataHub Entities API
  slug: datahub-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datahub/openapi/datahub-entities-api-openapi.yml
- filename: datahub-platform-api-openapi.yml
  format: yaml
  label: DataHub Platform API
  slug: datahub-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datahub/openapi/datahub-platform-api-openapi.yml
- filename: datahub-relationships-api-openapi.yml
  format: yaml
  label: DataHub Relationships API
  slug: datahub-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datahub/openapi/datahub-relationships-api-openapi.yml
- filename: datahub-timeline-api-openapi.yml
  format: yaml
  label: DataHub Timeline API
  slug: datahub-timeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datahub/openapi/datahub-timeline-api-openapi.yml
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
  domain: datahub.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
- bimi: false
  caa:
  - 0 iodef "mailto:infrastructure-staff@python.org"
  - 0 issue "amazon.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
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
- cert_expires: Mar  9 14:51:21 2027 GMT
  host: datahub.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 18:38:00 2027 GMT
  host: docs.datahub.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DataHub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DataHub, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DataHub
provider_slug: datahub
slug: datahub-domain-security
source_filename: datahub-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: datahub.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 14:51:21 2027 GMT\n  hsts: false\n- host: docs.datahub.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 18:38:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: pypi.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  2 03:38:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: datahub.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: pypi.org\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:infrastructure-staff@python.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datahub/security/datahub-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Data Catalog
- Data Discovery
- Data Governance
- Data Lineage
- Metadata
- Real-Time
---
