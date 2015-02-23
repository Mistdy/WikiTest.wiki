### *Notes:* 
- Each object contains ***Links*** array property where each item in the array is a link description object which describes the link relations of the instances. The link relations are described by the ***href*** and ***templated*** properties. For more details on the HAL conventions see: [Hypertext Application Language] (http://stateless.co/hal_specification.html).

-  Search Specifications:
  -- Requirements: Search is case-sensitive. 
  - Search Types: 
  1. Query string can be specified using the SQL like query language which searches through available article rating resources by using the basic SQL syntax. 
  2. In contrast to the query string, phrase string should contain keyword or exact sentence. Only article ratings that contain phrase string in at least one of the search fields will be listed. Search fields are: rating creator and article name. 