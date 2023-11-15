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
Two main patterns were reused: i) the Sensor, Observation, Sample, and Actuator (SOSA) that is a revised and expanded version of the Stimulus
Sensor Observation (SSO) ODP 5; ii) the OWL and SKOS pattern to model different parts of the same conceptualisation side by side (Formal / Semi-Formal Hybrids -- Part OWL, Part SKOS), as described in https://www.w3.org/2006/07/SWD/SKOS/skos-and-owl/master.html. In particular, this pattern was used for the codelist definitions which is also in alignment with the ISO/IS 19150-2 (Rules for developing ontologies in the Web Ontology Language), and with the common practice of different standards, e.g., https://www.w3.org/TR/vocab-data-cube/#schemes-hierarchy.
In detail, we model the codelist is modelled through the definition of a SKOS ConceptScheme and an OWL Class that associated between each other via the rdfs:seeAlso property. The OWL class is defined as as subclass of SKOS Concept establishing the connection with SKOS (in the same way as the standard W3C data cube ontology). Then the values of the codelist are modelled as individuals of type SKOS Concept and the OWL class of the codelist, and they are connected to the SKOS ConceptScheme via skos:inScheme (as it should). Finally, to be more precise, the OWL class includes the axiom to say that the possible individuals of this class are only those that are defined (via owl:oneOf). Except from the owl:oneOf axiom, this is the same modelling approach used in the definition of the Standard W3C Data Cube ontology. 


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