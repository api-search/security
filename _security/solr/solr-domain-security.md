---
api_specs:
- filename: solr-collections-api-openapi.yml
  format: yaml
  label: Apache Solr Collections API
  slug: solr-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solr/openapi/solr-collections-api-openapi.yml
- filename: solr-collectionsadminhandler-api-openapi.yml
  format: yaml
  label: Apache Solr CollectionsAdminHandler API
  slug: solr-collectionsadminhandler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solr/openapi/solr-collectionsadminhandler-api-openapi.yml
- filename: solr-config-api-openapi.yml
  format: yaml
  label: Apache Solr Config API
  slug: solr-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solr/openapi/solr-config-api-openapi.yml
- filename: solr-cores-api-openapi.yml
  format: yaml
  label: Apache Solr Cores API
  slug: solr-cores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solr/openapi/solr-cores-api-openapi.yml
- filename: solr-schema-api-openapi.yml
  format: yaml
  label: Apache Solr Schema API
  slug: solr-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solr/openapi/solr-schema-api-openapi.yml
- filename: solr-shards-api-openapi.yml
  format: yaml
  label: Apache Solr Shards API
  slug: solr-shards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solr/openapi/solr-shards-api-openapi.yml
- filename: solr-update-api-openapi.yml
  format: yaml
  label: Apache Solr Update API
  slug: solr-update-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solr/openapi/solr-update-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:root@apache.org"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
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
  host: solr.apache.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Apache Solr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apache Solr, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apache Solr
provider_slug: solr
slug: solr-domain-security
source_filename: solr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: solr.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apache.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:root@apache.org\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/solr/security/solr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Search
- Enterprise Search
- Full-Text Search
- Open Source
- Lucene
- Indexing
---
