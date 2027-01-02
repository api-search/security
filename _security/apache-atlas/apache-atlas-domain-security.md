---
api_specs:
- filename: apache-atlas-discovery-api-openapi.yml
  format: yaml
  label: Apache Atlas Discovery API
  slug: apache-atlas-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-atlas/openapi/apache-atlas-discovery-api-openapi.yml
- filename: apache-atlas-entities-api-openapi.yml
  format: yaml
  label: Apache Atlas Entities API
  slug: apache-atlas-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-atlas/openapi/apache-atlas-entities-api-openapi.yml
- filename: apache-atlas-glossary-api-openapi.yml
  format: yaml
  label: Apache Atlas Glossary API
  slug: apache-atlas-glossary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-atlas/openapi/apache-atlas-glossary-api-openapi.yml
- filename: apache-atlas-lineage-api-openapi.yml
  format: yaml
  label: Apache Atlas Lineage API
  slug: apache-atlas-lineage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-atlas/openapi/apache-atlas-lineage-api-openapi.yml
- filename: apache-atlas-relationships-api-openapi.yml
  format: yaml
  label: Apache Atlas Relationships API
  slug: apache-atlas-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-atlas/openapi/apache-atlas-relationships-api-openapi.yml
- filename: apache-atlas-types-api-openapi.yml
  format: yaml
  label: Apache Atlas Types API
  slug: apache-atlas-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-atlas/openapi/apache-atlas-types-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apache.org
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 20 20:48:06 2027 GMT
  host: www.apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 20:48:06 2027 GMT
  host: atlas.apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Apache Atlas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apache Atlas, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apache Atlas
provider_slug: apache-atlas
slug: apache-atlas-domain-security
source_filename: apache-atlas-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: atlas.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apache.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/apache-atlas/security/apache-atlas-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Apache
- Big Data
- Compliance
- Data Governance
- Data Lineage
- Hadoop
- Metadata
- Open Source
- Data Catalog
---
