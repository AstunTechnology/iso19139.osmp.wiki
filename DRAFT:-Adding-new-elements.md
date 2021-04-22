## Define in osmp.xsd

New elements need to be defined and documented in `src/main/plugin/iso19139.osmp/schema/extensions/osmp/osmp.xsd`.

## Define code-lists 

Code-lists must be defined in `src/main/plugin/iso19139.osmp/loc/eng/codelists.xml` as well as being enumerated in `osmp.xsd` above. see https://github.com/AstunTechnology/iso19139.osmp/blob/3.10.x/src/main/plugin/iso19139.osmp/loc/eng/codelists.xml#L2358 for an example. 

Note that the enumeration in `osmp.xsd` is used for validation purposes, and the enumeration in `codelists.xml` is for display (so can differentiate between the stored value and a more friendly display label if required).

## Provide translations

Strings for new elements must be translated in `src/main/plugin/iso19139.osmp/loc/eng/labels.xml`. See https://github.com/AstunTechnology/iso19139.osmp/blob/3.10.x/src/main/plugin/iso19139.osmp/loc/eng/labels.xml#L3572.

Note the use of the `context` attribute where there may be multiple elements in the xml record with the same name. The context defines the parent element where this particular label should be used.

## Define conditionality

Define mandatory or optional elements in `osmp.xsd` using the `minOccurs` and `maxOccurs` attributes. You can define an element block to be optional, but require the elements within it to be mandatory if present, with judicious use of these attributes.

To ensure your mandatory element is displayed with an asterisk in the editor, add the `<condition>mandatory</condition>` element in `labels.xml`.

## Display in the editor interface

The default and advanced layouts for the editor interface are each defined as a `<view>` in `src/main/plugin/iso19139.osmp/layout/config-editor.xml`. The simplest approach is to define a `<section>` for the parent element for your new element, if it's not present already.

For example, the parent element for the new ` <osmp:OS_FeatureCatalogueDescription>` element is ` <gmd:contentInfo>` so we can define a section for that element as follows (see https://github.com/AstunTechnology/iso19139.osmp/blob/3.10.x/src/main/plugin/iso19139.osmp/layout/config-editor.xml#L3615):

```
<section xpath="/gmd:MD_Metadata/gmd:contentInfo" or="contentInfo"`
       in="/gmd:MD_Metadata"/>
```
This will use the definition in the xsd to decide how to display the elements, using GeoNetwork's default definitions. This can be overwritten- see other elements within `config-editor.xml` for examples.

**TODO: document how to add buttons so you can add more than one of something etc**

## TODO: additional validation in the form of new schematron rules

## TODO: how to actually see your changes

