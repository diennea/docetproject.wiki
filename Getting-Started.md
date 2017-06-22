# Introduction
_Docet_ is a powerful online document manager coinceived with the goal of making it easy to create multi-package online help into existing JavaEE Web applications. One of the main goal that has been driving _Docet_ development is to provide a simple integration into existing applications so as to focus right away on designing and writing your online documentation. 

Additionally, when it comes to writing online guides, _Docet_ is also a language, based on an html-like syntax, as such pretty easy to grasp and exploit via existing tools and IDEs. Accordingly, guides are collections of html files that, after undergoing a validation and a subsequent parsing stage via a provided Maven plugin, are organized in so-called documentation packages: these are simple zip files, containing any necessary page and media resource (currently png images only) along with a pre-compiled index to support text searches. Packages can then be unzipped and "registered" via a locator service to the _Docet_ engine which, upon request, will be able to process a requested page and provide a version suitable to be rendered as an actual Web page or being exploited as a part of a pdf document: in both cases parsing a page is a complete runtime process starting upon request.

Summarizing Docet is both a _(i) Java engine for serving online documentation_ and a _(ii) language for writing documents_ as well, along with the tools needed for validating and generating pre-processed documentation packages.


