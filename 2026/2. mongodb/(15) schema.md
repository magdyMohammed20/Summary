(1) schema
------------
==> is structured framework or plan it's way to organize and interpret information
==> it describes how the data should look (fields, types and rules)

(2) mongodb is schemaless but sometimes in real worlds apps we need to specify schema

(3) approaches for schema
---------------------------
==> Approach1: all documents have different attributes (EX: for product can have 'name' or 'title' field)
==> Approach2: document have fixed attributes (name - price - brand) but sometimes any document can have extra attribute(s)
==> Approach3: document have schema which is fixed for all documents