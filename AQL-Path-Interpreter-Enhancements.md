C. Chevalley 22.04.2022

This is related to CR #737

## Background

The actual path for a given AQL expression can be complex to determine for an access in the DB. One of the beauty of AQL is to enable piece of information to be distributed anywhere in the data architecture (f.e. blood pressure can result of a patient visit, a health assessment etc.), or, even, be represented several times at different location within the same template. 

To address this challenge, we resolve data access path (e.g. SQL) from the Meta Data provided by the operational template. Operational Templates are actually JSON processed as a so-called "WebTemplate" which ease significantly the navigation in the structure.

Unless the user specify a fully qualified AQL path from a composition root (which is rarely done and defeat the rationale of AQL), the AQL processor construct a SQL expression based on the meta data provided by the templates (knowledge) maintained by ehrbase. 

To keep it simple, we have essentially three types of AQL resolution.

1. Trivial path: these are unambiguously determined in simple templates. For example:
2. Node/name predicate based identification: this is required whenever a data item is located in a tree which node has to be identified by a name. For example sections in a document are identified by a name although they all use the same archetype (and hence the resolution is ambiguous)
3. Occurrence based identification: this is happening when the value item is part of an array. For example a medication list.

The enhancements addresses the non trivial aspects (2 & 3).

## Path Identification Based on node/name predicates

A good example of this issue is given by the ["International Patient Summary" template](https://ckm.openehr.org/ckm/templates/1013.26.376/mindmap)

All 2nd level nodes (Medication Summary, Allergies & Intolerances etc. ) are actually represented by the same archetype (openEHR-EHR-SECTION.adhoc.v1) with a node/name predicate:

```
[openEHR-EHR-COMPOSITION.health_summary.v1]/content[openEHR-EHR-SECTION.adhoc.v1, 'Medication Summary']
[openEHR-EHR-COMPOSITION.health_summary.v1]/content[openEHR-EHR-SECTION.adhoc.v1, 'Allergies &amp; Intolerances']
...
```

The json canonical representation (and similarly the DB representation) doesn't identify node with the inclusion of the name. The node name is an attribute and passed into the referenced block:

```
    {
      "_type": "SECTION",
      "name": {
        "_type": "DV_TEXT",
        "value": "Clinical Background"
      },
      "items": [],
       "archetype_node_id": "openEHR-EHR-SECTION.adhoc.v1"
     },
```

This is actually expected since we need to support the containment expression which doesn't include predicate and more generally, AQL expression without this predicate. The issue is that in the absence of a name predicate whenever an archetype has multiple occurrences, we have to iterate when seeking for a value point down the tree structure. This approach has resulted in unexpected Cartesian products. 

One important remark is that, at the moment, we have to use *full* json SQL path resolution. We will potentially evaluate and use JSONPATH in a future version.

Since PostgreSQL json expression doesn't support wildcard or conditional on attribute, we use a specific function to extract a node by its predicate (`ehr.aql_node_name_predicate(<jsonb structure>,'<a node name predicate>','the path of node to check for name/value predicate')`)

The new approach is based on identifying unique paths matching an AQL path (which can be referenced by a CONTAINS) by traversing the meta data of the WebTemplate. Please note that a value point may be represented multiple time and at different locations within a single template, although this is seldom observed. This is the reason we have multi-paths afferent to a given variable.

Assuming an AQL query in the form

```
Select 	o0/data[at0001]/events[at0002]/data[at0003]/items[at0004]/value/magnitude as Systolic__magnitude,
		e/ehr_id/value as ehr_id
		from EHR e
        	contains OBSERVATION o0[openEHR-EHR-OBSERVATION.sample_blood_pressure.v1]
            where o0/data[at0001]/events[at0002]/data[at0003]/items[at0004]/value/magnitude < 80"
```

The issue is to figure in which template archetype `openEHR-EHR-OBSERVATION.sample_blood_pressure.v1` is located and what is the actual path to access it.

To achieve this goal, we now use pre-calculated json SQL query path where the name predicate is explicitly given whenever a node occurs multiple times and is differentiated by a name. We do it this way as the above function has a processing cost and adds to the complexity of the querying pattern. This is mostly done in Class `org.ehrbase.util. WebTemplateNodeQuery` as invoked by KnowledgeCacheService.

## Lateral Joins Refactoring

Whenever querying on value points within an array, the query resulted in (wrong) Cartesian product. This is clearly stated in [PR 807](https://github.com/ehrbase/ehrbase/pull/807) 

Basically, the SQL expression dealing with array elements was:

```sql
select
  array_2089617651_1.var_2089617651_2 as "medication",
  array_2089617651_3.var_2089617651_4 as "dosage"
from "ehr"."entry"
  right outer join "ehr"."composition" as "composition_join"
    on "composition_join"."id" = "ehr"."entry"."composition_id"
  right outer join "ehr"."ehr" as "ehr_join"
    on "ehr_join"."id" = "composition_join"."ehr_id"
  join lateral (
  select (ehr.xjsonb_array_elements(("ehr"."entry"."entry"#>>'{/composition[openEHR-EHR-COMPOSITION.medication_list.v1],/content[openEHR-EHR-INSTRUCTION.medication_order.v3],0,/activities,/activities[at0001]}')::jsonb))#>>'{/description[at0002],/items[at0070],0,/value,value} 
 AS var_2089617651_2) as "array_2089617651_1"
    on true
join lateral (
  select (ehr.xjsonb_array_elements(("ehr"."entry"."entry"#>>'{/composition[openEHR-EHR-COMPOSITION.medication_list.v1],/content[openEHR-EHR-INSTRUCTION.medication_order.v3],0,/activities,/activities[at0001]}')::jsonb))#>>'{/description[at0002],/items[at0009],0,/value,value}' 
 AS var_2089617651_4) as "array_2089617651_3"
    on true                                    
where (
  "ehr"."entry"."template_id" = 'vitagroup-medication-list.v0'
  and ("ehr"."entry"."template_id" IN  ( 'vitagroup-medication-list.v0' )  AND "ehr_join"."id" = 'e2bc917a-b503-4e84-9489-303018fefd0f')
)
```

The combination of the two lateral joins caused the Cartesian product.

The factorization principle is to express the lateral join only on the needed part (that is where the actual array elements decomposition takes place) and to express the remaining path as a function of this lateral. For example, the above example becomes:

```sql
select
  array_2089617651_1.var_2089617651_2#>>'{/description[at0002],/items[at0070],0,/value,value}' as "medication",
  array_2089617651_1.var_2089617651_2#>>'{/description[at0002],/items[at0009],0,/value,value}' as "dosage"
from "ehr"."entry"
  right outer join "ehr"."composition" as "composition_join"
    on "composition_join"."id" = "ehr"."entry"."composition_id"
  right outer join "ehr"."ehr" as "ehr_join"
    on "ehr_join"."id" = "composition_join"."ehr_id"
  join lateral (
  select (ehr.xjsonb_array_elements(("ehr"."entry"."entry"#>>'{/composition[openEHR-EHR-COMPOSITION.medication_list.v1],/content[openEHR-EHR-INSTRUCTION.medication_order.v3],0,/activities,/activities[at0001]}')::jsonb)) 
 AS var_2089617651_2) as "array_2089617651_1"
    on true
where (
  "ehr"."entry"."template_id" = 'vitagroup-medication-list.v0'
  and ("ehr"."entry"."template_id" IN  ( 'vitagroup-medication-list.v0' )  AND "ehr_join"."id" = 'e2bc917a-b503-4e84-9489-303018fefd0f')
)
```

As a corollary, this also simplifies the expression significantly. 