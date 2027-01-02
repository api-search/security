---
api_specs:
- filename: eclipse-rdf4j-namespaces-api-openapi.yml
  format: yaml
  label: Eclipse RDF4J Namespaces API
  slug: eclipse-rdf4j-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eclipse-rdf4j/openapi/eclipse-rdf4j-namespaces-api-openapi.yml
- filename: eclipse-rdf4j-protocol-api-openapi.yml
  format: yaml
  label: Eclipse RDF4J Protocol API
  slug: eclipse-rdf4j-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eclipse-rdf4j/openapi/eclipse-rdf4j-protocol-api-openapi.yml
- filename: eclipse-rdf4j-repositories-api-openapi.yml
  format: yaml
  label: Eclipse RDF4J Repositories API
  slug: eclipse-rdf4j-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eclipse-rdf4j/openapi/eclipse-rdf4j-repositories-api-openapi.yml
- filename: eclipse-rdf4j-transactions-api-openapi.yml
  format: yaml
  label: Eclipse RDF4J Transactions API
  slug: eclipse-rdf4j-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eclipse-rdf4j/openapi/eclipse-rdf4j-transactions-api-openapi.yml
- filename: eclipse-rdf4j-graph-store-api-openapi.yml
  format: yaml
  label: Eclipse RDF4J Graph Store API
  slug: eclipse-rdf4j-graph-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eclipse-rdf4j/openapi/eclipse-rdf4j-graph-store-api-openapi.yml
- filename: eclipse-rdf4j-sparql-api-openapi.yml
  format: yaml
  label: Eclipse RDF4J SPARQL API
  slug: eclipse-rdf4j-sparql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eclipse-rdf4j/openapi/eclipse-rdf4j-sparql-api-openapi.yml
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
  domain: rdf4j.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 11 22:32:18 2027 GMT
  host: www.rdf4j.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 22:32:18 2027 GMT
  host: rdf4j.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Eclipse RDF4J Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Eclipse RDF4J, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Eclipse RDF4J
provider_slug: eclipse-rdf4j
slug: eclipse-rdf4j-domain-security
source_filename: eclipse-rdf4j-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rdf4j.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 22:32:18 2027 GMT\n  hsts: false\n- host: rdf4j.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 22:32:18 2027 GMT\n  hsts: false\ndomains:\n- domain: rdf4j.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eclipse-rdf4j/security/eclipse-rdf4j-domain-security.yml
summary_line: TLSv1.3
tags:
- Eclipse Foundation
- Java
- Linked Data
- Open Source
- RDF
- Semantic Web
- SPARQL
- Triple Store
---
