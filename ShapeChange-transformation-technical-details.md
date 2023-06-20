This section provides a technical extension to what our paper described in section **4.2.1 reusing and Reengineering Non-Ontological**
**Resources**. As transformation using ShapeChange was a key element, we decided to share more technical details here as an addition to the overview presented in the paper.

# ShapeChange config

The primary mechanism for providing arguments to ShapeChange is the configuration file. Through this, one can specify how elements from the source model are transformed into the target one. A configuration file itself is an XML (Extensible Markup Language) file, where the root element _<ShapeChangeConfiguration>_ wraps five core elements: _<input>_, _<targets>_, _<log>_, _<dialog>_ and _<transformers>_. GloSIS implementation re-used the default configuration provided with ShapeChange for testing purposes.
The vanilla configuration file had to be adjusted for GloSIS transformation needs. Namely, each package had its corresponding configuration file through the _<input>_ node. Besides a few operational changes made for convenience, the imperative changes had to be made to the _<targets>_ node. ShapeChange’s documentation brings a boilerplate code for the UML to RDF/OWL transformation. With that said, to customize the conversion desirably, several changes were needed to the referenced snippet:

* Removing inputs="TRF" from <TargetOwl> node, as no transformer was used.
* Adjusting the value of URIbase to http://w3id.org/glosis/model.
* Adding source targetParameter, which describes the source model.
* Appending namespaces of additional vocabularies (under <namespaces> node) that define target terms used in the customized transformation rules These include: ssn, sosa, lcc-cr, iso19115-1, om, foaf.
* Introducing additional mapping rules under the _<RdfTypeMapEntries>_ node:
1. OM_CategoryObservation xx sosa:ObservableProperty
2. OM_Measurement xx sosa:Observation
3. CountryCodeValue xx lcc-cr:Alpha2Code
4. DQ_PositionalAccuracy xx ssn:Property
5. CI_ResponsibleParty xx foaf:Agent
6. TM_Instant xx xsd:dateTime