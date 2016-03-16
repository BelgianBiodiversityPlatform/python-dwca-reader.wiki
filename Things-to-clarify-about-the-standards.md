# Where is the updated, authoritative document about Darwin Core Archives?

* [http://rs.tdwg.org/dwc/terms/guides/text/index.htm](http://rs.tdwg.org/dwc/terms/guides/text/index.htm) ?
* [Darwin Core Archive Format, Reference Guide to the XML Descriptor File](http://www.gbif.org/resource/80639) ?

# Doubts, questions and inconsistencies

In http://rs.tdwg.org/dwc/terms/guides/text/index.htm, there's no default value for the `metadata` attribute of `archive`. According to the Darwin Core Archive Format, Reference Guide to the XML Descriptor File, if there's no Metafile the metadata should be named `EML.xml`. It seems nothing is specified when we have à Metafile, but no metadata attribute. What would make more sense:
* Also look for a default `EML.xml` ?
* Assume there's no metadata ?

