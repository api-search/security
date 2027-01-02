---
api_specs:
- filename: apache-opennlp-chunking-api-openapi.yml
  format: yaml
  label: Apache OpenNLP Chunking API
  slug: apache-opennlp-chunking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-opennlp/openapi/apache-opennlp-chunking-api-openapi.yml
- filename: apache-opennlp-document-categorization-api-openapi.yml
  format: yaml
  label: Apache OpenNLP Document Categorization API
  slug: apache-opennlp-document-categorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-opennlp/openapi/apache-opennlp-document-categorization-api-openapi.yml
- filename: apache-opennlp-language-detection-api-openapi.yml
  format: yaml
  label: Apache OpenNLP Language Detection API
  slug: apache-opennlp-language-detection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-opennlp/openapi/apache-opennlp-language-detection-api-openapi.yml
- filename: apache-opennlp-lemmatization-api-openapi.yml
  format: yaml
  label: Apache OpenNLP Lemmatization API
  slug: apache-opennlp-lemmatization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-opennlp/openapi/apache-opennlp-lemmatization-api-openapi.yml
- filename: apache-opennlp-models-api-openapi.yml
  format: yaml
  label: Apache OpenNLP Models API
  slug: apache-opennlp-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-opennlp/openapi/apache-opennlp-models-api-openapi.yml
- filename: apache-opennlp-named-entity-recognition-api-openapi.yml
  format: yaml
  label: Apache OpenNLP Named Entity Recognition API
  slug: apache-opennlp-named-entity-recognition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-opennlp/openapi/apache-opennlp-named-entity-recognition-api-openapi.yml
- filename: apache-opennlp-parsing-api-openapi.yml
  format: yaml
  label: Apache OpenNLP Parsing API
  slug: apache-opennlp-parsing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-opennlp/openapi/apache-opennlp-parsing-api-openapi.yml
- filename: apache-opennlp-pos-tagging-api-openapi.yml
  format: yaml
  label: Apache OpenNLP POS Tagging API
  slug: apache-opennlp-pos-tagging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-opennlp/openapi/apache-opennlp-pos-tagging-api-openapi.yml
- filename: apache-opennlp-sentence-detection-api-openapi.yml
  format: yaml
  label: Apache OpenNLP Sentence Detection API
  slug: apache-opennlp-sentence-detection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-opennlp/openapi/apache-opennlp-sentence-detection-api-openapi.yml
- filename: apache-opennlp-tokenization-api-openapi.yml
  format: yaml
  label: Apache OpenNLP Tokenization API
  slug: apache-opennlp-tokenization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apache-opennlp/openapi/apache-opennlp-tokenization-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:root@apache.org"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "letsencrypt.org"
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
  host: opennlp.apache.org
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
name: Apache OpenNLP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apache OpenNLP, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apache OpenNLP
provider_slug: apache-opennlp
slug: apache-opennlp-domain-security
source_filename: apache-opennlp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: opennlp.apache.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apache.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:root@apache.org\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n \
  \   checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apache-opennlp/security/apache-opennlp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Machine Learning
- Natural Language Processing
- Text Processing
- Apache
- Open Source
- Java
---
