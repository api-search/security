---
api_specs:
- filename: kegg-conv-api-openapi.yml
  format: yaml
  label: Kyoto Encyclopedia of Genes and Genomes (KEGG) conv API
  slug: kegg-conv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kegg/openapi/kegg-conv-api-openapi.yml
- filename: kegg-ddi-api-openapi.yml
  format: yaml
  label: Kyoto Encyclopedia of Genes and Genomes (KEGG) ddi API
  slug: kegg-ddi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kegg/openapi/kegg-ddi-api-openapi.yml
- filename: kegg-find-api-openapi.yml
  format: yaml
  label: Kyoto Encyclopedia of Genes and Genomes (KEGG) Find API
  slug: kegg-find-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kegg/openapi/kegg-find-api-openapi.yml
- filename: kegg-get-api-openapi.yml
  format: yaml
  label: Kyoto Encyclopedia of Genes and Genomes (KEGG) Get API
  slug: kegg-get-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kegg/openapi/kegg-get-api-openapi.yml
- filename: kegg-info-api-openapi.yml
  format: yaml
  label: Kyoto Encyclopedia of Genes and Genomes (KEGG) Info API
  slug: kegg-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kegg/openapi/kegg-info-api-openapi.yml
- filename: kegg-link-api-openapi.yml
  format: yaml
  label: Kyoto Encyclopedia of Genes and Genomes (KEGG) Link API
  slug: kegg-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kegg/openapi/kegg-link-api-openapi.yml
- filename: kegg-list-api-openapi.yml
  format: yaml
  label: Kyoto Encyclopedia of Genes and Genomes (KEGG) List API
  slug: kegg-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kegg/openapi/kegg-list-api-openapi.yml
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
  domain: kegg.jp
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: kegg.jp
  https: false
  https_record:
    present: false
- cert_expires: Jan 12 19:01:39 2027 GMT
  host: www.kegg.jp
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 28 19:38:46 2027 GMT
  host: rest.kegg.jp
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kyoto Encyclopedia of Genes and Genomes (KEGG) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kyoto Encyclopedia of Genes and Genomes (KEGG), probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Kyoto Encyclopedia of Genes and Genomes (KEGG)
provider_slug: kegg
slug: kegg-domain-security
source_filename: kegg-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kegg.jp\n  https_record:\n    present: false\n  https: false\n- host: www.kegg.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 12 19:01:39 2027 GMT\n  hsts: false\n- host: rest.kegg.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 28 19:38:46 2027 GMT\n  hsts: false\ndomains:\n- domain: kegg.jp\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kegg/security/kegg-domain-security.yml
summary_line: TLSv1.2
tags:
- Bioinformatics
- Genomics
- Life Sciences
- Pathways
- Metabolomics
- Drug Targets
- Disease
- Chemical Compounds
- Enzymes
- Orthology
---
