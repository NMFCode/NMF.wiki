The main purpose of the Models project is to represent models. Thus, the project contains of a framework to represent models, a meta-metamodel ([[NMeta]]) and a transformation to transform metamodels into code models of the System.CodeDOM namespace that can be used to generate code.

Furthermore, the project contains classes for model repositories and serialization from and to XMI. This serialization is mostly compatible with the XMI created by EMF. Thus, a model conforming to an Ecore metamodel can be deserialized using an appropriate NMeta metamodel and vice versa. This NMeta metamodel can be obtained through a transformation.

(More documentation is to come...)