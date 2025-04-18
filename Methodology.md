## NeOn Methodology

NeOn Methodology (\textit{NEtworking ONtologies}) is one of the state of the
art methodologies for building ontologies, which was developed in the course of
NeOn Project's\footnote{\url{https://neon-project.org/}} work. The main
objective of this methodology is to support both the collaborative aspects of
ontology development and the reuse and dynamic evolution of ontology networks
\cite{Gomez2009}. The methodology identifies nine scenarios for building
ontologies and ontology networks, which can be combined in different ways, but
always including Scenario 1: 

![Ne-On_Scenarions](https://github.com/glosis-ld/glosis/assets/557493/69309f57-4bc7-40ba-9645-3fefe52b3ea8)
*NeOn Methodology - scenarios for building Ontology Networks*

* From specification to implementation
* Reusing and re-engineering non-ontological resources (NORs) 
* Reusing ontological resources 
* Reusing and re-engineering ontological resources 
* Reusing and merging ontological resources
* Reusing, merging and re-engineering ontological resources 
* Reusing ontology design patterns 
* Restructuring ontological resources 
* Localising ontological resources 


The NeOn methodology was adopted and used as reference for building the GloSIS ontology, applying some of the identified scenarios. In particular the following scenarios were used: \begin{itemize} 
* Scenario 1: From specification to implementation - this scenario is made up of the core activities that have to be performed in any ontology development.  
* Scenario 2: Reusing and re-engineering non-ontological resources - developers should decide according to the requirements in the ORSD (Ontology Requirements Specification Document) which existing NORs can be reused to build an ontology and then transform the selected NORs into ontologies; this will be further described in section~\ref{sec:reeng}.  
* Scenario 3: Reusing ontological resources - existing ontological resources are used for building ontology networks - as a whole, only one part or module, or ontology statements; this will be further described in section~\ref{sec:Reusing}.  
* Scenario 7: Reusing ontology design patterns - ontology developers access ODPs (Ontology Design Patterns) repositories to reduce modeling difficulties, to speed up the modeling process, or to check the adequacy of modeling decisions.
\end{itemize}

### Patterns reused
Two main patterns were reused: 
1. the Sensor, Observation, Sample, and Actuator (SOSA) that is a revised and expanded version of the Stimulus
Sensor Observation (SSO) ODP 5; 
1. the OWL and SKOS pattern to model different parts of the same conceptualisation side by side (Formal / Semi-Formal Hybrids -- Part OWL, Part SKOS), as described in https://www.w3.org/2006/07/SWD/SKOS/skos-and-owl/master.html. 

In particular, the latter pattern was used for the codelist definitions which is also in alignment with the ISO 19150-2 (Rules for developing ontologies in the Web Ontology Language) Section 6.7.2.3 [1], and with the common practice of different standards, e.g., https://www.w3.org/TR/vocab-data-cube/#schemes-intro.

In detail, the codelists are modelled through the definition of a SKOS ConceptScheme and an OWL Class (as defined in ISO and the W3C data cube example). The OWL class is defined as as subclass of SKOS Concept establishing the connection with SKOS (as defined in standard and in the in the W3C data cube ontology example). The OWL Class and the SKOS conceptScheme are associated between each other via the rdfs:seeAlso property (as in W3C data cube example, instead of the dct:isFormatOf property proposed in ISO to avoid relying in other vocabularies). 
Then the values of the codelist are modelled as individuals of type SKOS Concept and the OWL class of the codelist (as defined in ISO and the W3C data cube example), and they are connected to the SKOS ConceptScheme via skos:inScheme (as defined in ISO and W3C data cube example). Additionally, to be more precise, the OWL class includes the axiom to say that the possible individuals of this class are only those that are defined (via owl:oneOf). Except from the owl:oneOf axiom, this is the same modelling approach proposed by ISO and used in the specification of the W3C Data Cube ontology. ISO proposed the use of a SKOS:Collection to list all possible values via the property skos:members. So the use of oneOf is similar, as it enables a class to be described by exhaustively enumerating its instances as a collection, but provides a more formal definition than using SKOS:collection. 

[1] A preview https://cdn.standards.iteh.ai/samples/75709/927d06d6331a456e9606ffcf7e57cd11/ISO-19150-2-2015-Amd-1-2019.pdf . It reads: : "A CODELIST is implemented as a Class <OWL> and as a skos:ConceptScheme. The code list Class <OWL> is a subclass of skos:Concept. Since a concept scheme resource is an RDF individual, the concept scheme and OWL classes corresponding to the CODELIST are identified by different URIs for compliancy with OWL as used in this part of ISO 19150. The link between the OWL class and the concept scheme representing the CODELIST must therefore be formally asserted with an explicit property. The members of the CODELIST are implemented as RDF resources that are members of the code list Class <OWL>, i.e. as individuals whose rdf:type is the code list Class <OWL>. The code list members are associated with the concept scheme using the standard skos:inScheme property...."


## Iterative-Incremental Model 

The iterative-incremental model is based on the continuous improvement and extension of the ontology
network resulted from performing multiple iterations with cyclic feedback
and adaptation. This model was used for building the GloSIS ontology.
Firstly, a set of basic requirements was created; from these
requirements, a subset was chosen and considered in the development of
the ontology network. The partial result was reviewed, the risk of
continuing with the next iteration was analysed, and the initial set of
requirements was increased and/or modified in the next iteration. The
ontology is continuously being reviewed and improved, according to the
requirements and needs of the users/developers. The process is further
described in section 5. 