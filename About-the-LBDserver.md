Welcome to the lbdserver-client-api wiki! The LBDserver project is a research project at Ghent University (Belgium) and RWTH Aachen University (Germany) which provides data patterns for the organisation, linking and querying of heterogeneous building project data in a federated way. An in-depth discussion on the LBDserver is described in ([Werbrouck et al., 2022](http://semantic-web-journal.org/system/files/swj3032.pdf)).

# Basic Concepts
The LBDserver project heavily relies on Web technologies provided by the [Solid Project](https://solidproject.org/). Using the concept of a [WebID](https://github.com/solid/webid-oidc-spec), people, organisations and digital actors have their own 'identity' on the Web, provided by a Solid 'Identity Provider' (IDP). Typically some Web storage is attached to a WebID, which is called a 'Pod' (Personal Online Data storage). A Pod can be seen as personal cloud storage: every 'resource' on a Pod has a URL, which makes it _dereferenceable_ on the Web. The 'card', i.e., the resource returned when dereferencing the WebID, is the primary RDF resource on the Pod which contains public information about the actor in question. Using access control modes "read", "write", "append" and "control", the owner of a resource can grant others specific access rights via their WebID. "Read", "Write" and "Append" are self-explanatory, "Control" means that someone can edit the access rights (i.e., the owner by default).

The fact that IDPs can be set up anywhere is very important to the LBDserver infrastructure, as it provides a way to address the 'double patchwork' that is present in the AEC (Architecture, Engineering, Construction) industry: a building project counts many stakeholders during its lifecycle, and every one of them participates in many projects at once. Typically, this is now solved by centralising the project data on a 'Common Data Environment' (CDE); a (commercial) Web ecosystem for managing AEC projects. 

This dependency on central CDEs introduces a dependency on the vendor of this ecosystem, which is often tightly integrated with BIM authoring tools provided by the same vendor. When the use of digital tools and resources is restricted to certain activities or building phases (e.g. design, construction), this is a feasible way of organising projects. However, when a digital (multi-)model is intended to be used for various purposes during its entire lifetime (maybe unknown at the moment of creation) the tight connection between data storage and data usage by CDE plugins becomes problematic, even more when proprietary formats are used. The decoupling between data and applications that base upon that data is one of the pillars of the Solid project. This makes sense in a federated Web environment, where data from different origins needs to be aggregated to solve complex problems. In the AEC industry, a separation which already takes place in centralised CDEs is when a certain activity needs to combine project-specific data (stored by the CDE) with contextual data (living somewhere on the Web, e.g., geospatial or governmental datasets). From this moment, the centralised CDE becomes a (big) node in a decentral network. A (third-party) service may now combine CDE-data and external (often open) datasets to produce meaningful results.

However, using the Solid ecosystem and the Semantic Web technologies it relies upon, it becomes possible to go one step further in decentralisation. By providing dereferenceable, semantically rich links to the datasets provided by other stakeholders of the project, it is possible that every stakeholder in the project maintains their own contributions locally, on their own 'Office Pod', regulating access to these resources in a fine-grained way. This is the baseline of the LBDserver.

# Breakdown structure of an LBDserver project
A core concept in the LBDserver is the "Aggregator". LBDserver aggregators are basically (LDP Containers)[https://www.w3.org/TR/ldp/], just like any other 'folder' on a Solid Pod. However, an aggregator may also contain resources that are not physically located on the Pod, in other words, it points to resources of other stakeholders, thereby allowing a client to easily discover relevant resources on the Web. An LBDserver project is thus an aggregation of the local contributions of every stakeholder for this specific project. Projects themselves can also be aggregated, according to a specific parameter. E.g. a rather obvious aggregator is the "LBDserver project registry" on each Pod, containing all project contributions of this office. However, other aggregators may exist independently on the Web, e.g. grouping all public buildings in a municipality. A 'higher-level' aggregator may then again aggregate these aggregators, for example to allow discovery of all public buildings in the entire region. Or all libraries, or ...

![aggregators1](https://raw.githubusercontent.com/LBD-Hackers/lbdserver-client-api/main/wiki/aggregators1.png)

The aforementioned LBDserver project registry can be discovered from the WebID of the office, by following the property 'lbds:hasProjectRegistry'. From there on, 'subcontainers' exist that correspond with the projects themselves. 

```
@prefix lbds: <https://w3id.org/lbdserver#> .

# Result when dereferencing an LBDserver project registry
<> a lbds:Aggregator ;
    ldp:contains <33c84871-bd74-4c0f-93d0-1715e72e8ab9/>, 
                 <ada1e631-03a3-41f1-aae0-d61670822c4d/>.
```

Every project needs to have an agreed-upon GUID, which allows finding an LBDserver project even when read access to the project registry is not granted: Solid LDP containers basically follow a folder structure, so by concatenating the URL of the project registry (which is public, although the registry maybe isn't) with the project GUID, a 'project access point' can be found. Every stakeholder can have their own project access point, which allows them to flexibly aggregate data from others (e.g. their subcontractors in the project). Their own contributions are also stored as a sub-folder of this project access point (_/local/_), which is effectively stored on the Pod. The '/local' containers of the others are 'virtually' contained, but nevertheless dereferenceable.

```
@prefix lbds: <https://w3id.org/lbdserver#> .

# Result when dereferencing a Project access point
<> lbds:aggregates <local/>, # The local contribution on the stakeholder's Pod 
                 <http://localhost:5000/office1/lbd/ada1e631-03a3-41f1-aae0-d61670822c4d/local/> . #The remote contribution on another stakeholder's Pod
```

In a local ('partial') project, several sub-registries exist. For now, there are two relevant ones: the 'Dataset Registry' and the 'Reference Registry'. The Dataset Registry contains project information and resources, the Reference Registry keeps track of the sub-document links and co-references, both to local identifiers (i.e., in datasets provided by the stakeholder herself) and remote identifiers (in datasets provided by other stakeholders or external parties).

```
<> <https://w3id.org/lbdserver#hasDatasetRegistry> <datasets/>;
    <https://w3id.org/lbdserver#hasReferenceRegistry> <references/>.
```

We're almost there. The Dataset Registry is a flat list of project files. Following the [DCAT](https://www.w3.org/TR/vocab-dcat-3/) specification, a "Dataset" ([dcat:Dataset](http://www.w3.org/ns/dcat#Dataset)) can have multiple "Distributions" ([dcat:Distribution](http://www.w3.org/ns/dcat#Distribution)). The 'Dataset' resolves to an RDF graph and provides metadata about the distributions (e.g. mime-types), but can also include discipline-specific information. For example, using the [CDC](https://mathib.github.io/cdc-ontology/) (Construction Dataset Context) ontology ([Bonduel, 2021](https://lirias.kuleuven.be/handle/123456789/674476)).

```
@prefix dc: <http://purl.org/dc/terms/> .
@prefix ldp: <http://www.w3.org/ns/ldp#> .
@prefix dcat: <http://www.w3.org/ns/dcat#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

<> a dcat:Dataset>, ldp:Resource, ldp:Container, ldp:BasicContainer;
    dc:identifier "0475ca9a-a2d9-4f1a-9eef-eb4d9ac72fcc";
    rdfs:label "semantics";
    rdfs:comment "This is the semantics of the duplex project";
    dcat:distribution <64d46083-8cb1-485a-b397-31179821993e>;

<64d46083-8cb1-485a-b397-31179821993e> a ldp:Resource, dcat:Distribution;
    dcat:mediaType <https://www.iana.org/assignments/media-types/text/turtle>;
    dcat:downloadURL <64d46083-8cb1-485a-b397-31179821993e>.
```

A distribution will have a [dcat:downloadURL](http://www.w3.org/ns/dcat#downloadURL)relationship, allowing clients to retrieve a dump of the distribution. In the LBDserver, by default one distribution is located on the Pod, as a resource contained in the container that describes the dataset. In this structure, a dataset will always be an LDP container as well. This is a strict LBDserver pattern: DCAT nor LDP does require this. 

The RDF-based metadata descriptions of project information allow external actors (e.g. middleware) to present a virtual folder structure based on a specific parameter. As described in ([Werbrouck et al., 2022b](link_coming_soon)), such virtual folder structures can also serve the purpose of creating standard-compliant views on federated LBDserver projects.

# Linking heterogeneous datasets
Data interoperability in the AEC industry is a widely researched topic. Open data formats such as the Industry Foundation Classes (IFC) are mostly used to describe construction-specific aspects of a built asset in a standardised, open manner. However, in the context of digital twins and further usage of the digital model throughout its building life cycle, the IFC data model finds its limits. Therefore, much attention has gone into modular data models based on Semantic Web technologies ('ontologies'/'vocabularies'), which have the W3C [Resource Description Framework](https://www.w3.org/RDF/) as the common, discipline-agnostic data structure. Vocabularies like the [Building Topology Ontology (BOT)](https://w3c-lbd-cg.github.io/bot/), the [Damage Topology Ontology (DOT)](https://alhakam.github.io/dot/), the [BuildingElement Ontology (BEO)](https://pi.pauwel.be/voc/buildingelement/index-en.html) and many others are combined to describe the many facets of a building in a modular way. 

However, to describe everything using RDF is desirable nor feasible. Apart from the fact that the industry's main BIM authoring tools still follow a file-based paradigm, there is no benefit in describing some (binary) information like photographs or point clouds using RDF. As the LBDserver aims to be a generic platform for federated building data, it cannot make any assumptions about the data type of the resources is bundles. Nevertheless, we want to be able to semantically connect sub-document identifiers of various nature: IFC GUIDs, URLs and URIs (RDF), CSV cells, sub-image pixel zones etc. This requirement should not only hold within the local project, but for all project data on the Web. To accomplish this, the LBDserver Reference Registry keeps track of which identifiers (with accompanying datasets and registries) are linked. This registry is inspired by the 'Linkset' part of the Information Container for Linked Document Delivery (ICDD, ISO 21597), but adapted to a federated LDP + DCAT context.

![concept1](https://raw.githubusercontent.com/LBD-Hackers/lbdserver-client-api/main/wiki/concept1.png)

An LBDserver 'Concept' is the abstract notion of anything that one might want to describe in the multi-model-based digital Twin. A Concept is never directly enriched, but it gets its 'meaning' via the representations in the heterogeneous datasets present in the project. Concepts in one Reference Registry can be aligned with concepts in the Reference Registries of other stakeholders' partial projects, using [owl:sameAs](http://www.w3.org/2002/07/owl#). This means that all URL-based identifiers in RDF-based resources effectively become 'co-references' of the same thing (reasoning required), but also non-RDF identifiers. For everything we might want to talk about in the federated project, concepts can thus be created in an asynchronous way by several stakeholders. Whenever it is found that a concept is effectively the same as another concept, registered by someone else, a bi-directional link can be created, to establish a graph of references for this concept.

![concept2](https://raw.githubusercontent.com/LBD-Hackers/lbdserver-client-api/main/wiki/concept2.png)


