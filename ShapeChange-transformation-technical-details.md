This section provides a technical extension to what our paper described in section **4.2.1 reusing and Reengineering Non-Ontological**
**Resources**. As transformation using ShapeChange was a key element, we decided to share more technical details here as an addition to the overview presented in the paper.

# ShapeChange config

The primary mechanism for providing arguments to ShapeChange is the configuration file. Through this, one can specify how elements from the source model are transformed into the target one. A configuration file itself is an XML (Extensible Markup Language) file, where the root element `ShapeChangeConfiguration` wraps five core elements: `input, targets, log, dialog, and transformers`. GloSIS implementation re-used the default configuration provided with ShapeChange for testing purposes.
The vanilla configuration file had to be adjusted for GloSIS transformation needs. Namely, each package had its corresponding configuration file through the `input` node. Besides a few operational changes made for convenience, the imperative changes had to be made to the `targets` node. ShapeChange’s documentation brings a boilerplate code for the UML to RDF/OWL transformation. With that said, to customize the conversion desirably, several changes were needed to the referenced snippet:

* Removing inputs="TRF" from `TargetOwl` node, as no transformer was used.
* Adjusting the value of URIbase to http://w3id.org/glosis/model.
* Adding source targetParameter, which describes the source model.
* Appending namespaces of additional vocabularies (under `namespaces` node) that define target terms used in the customized transformation rules These include: ssn, sosa, lcc-cr, iso19115-1, om, foaf.
* Introducing additional mapping rules under the `RdfTypeMapEntries` node:
1. OM_CategoryObservation xx sosa:ObservableProperty
2. OM_Measurement xx sosa:Observation
3. CountryCodeValue xx lcc-cr:Alpha2Code
4. DQ_PositionalAccuracy xx ssn:Property
5. CI_ResponsibleParty xx foaf:Agent
6. TM_Instant xx xsd:dateTime
* Introducing three new rules under the `EncodingRule` node:
1. **rule-owl-prop-voidable-as-minCardinality** , which encodes lower bound of multiplicity with 0 for voidable properties;
2. **rule-owl-prop-multiplicityAsUnqualifiedCardinalityRestriction**, which makes the multiplicity of a UML property encoded with unqualified cardinality restriction;
3. **rule-owl-prop-globalScopeByUniquePropertyName**, which makes ShapeChange determine if the name of a UML property from the application
schema is going to be unique within the ontology into which its OWL property representation has to be placed. If it is unique, the property converts to a globally scoped one.

# Transformation

Once the configuration was completed, the transformation was carried out by invoking the ShapeChange processor in the command line with the customized config file as an input.

`java -jar ShapeChange-2.9.1.jar
-Dfile.encoding=UTF-8 -c
myInfo/GloSIS-config.xml`