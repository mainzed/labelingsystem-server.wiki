# Version 1.0

The Labeling System API provides programmatic access to the Labeling System functionality and content.
Version 1 of the API is limited to the essentials of the workbench (Version ??) functionality.

The API is [REST API](http://en.wikipedia.org/wiki/Representational_State_Transfer "RESTful")
and uses a SQlite database for user authentication purposes.
Currently, return format for all endpoints is [JSON](http://json.org/ "JSON").

***

## Endpoints

### API path

    {host}/api/v1/

### Reference-Thesauri-Catalog (ReTCat) functions

#### General ReTCat functions

- **[<code>GET</code> retcat](retcat/GET_retcat)**
- **[<code>GET</code> retcat/:id](retcat/GET_retcat_id)**
- **[<code>GET</code> retcat/vocabulary/:id](retcat/GET_retcat_vocabulary_id)**
- **[<code>POST</code> retcat/vocabulary/:id](retcat/POST_retcat_vocabulary_id)**
- **[<code>PUT</code> retcat/vocabulary/:id](retcat/PUT_retcat_vocabulary_id)**
- **[<code>GET</code> retcat/info/qualities](retcat/GET_retcat_info_qualities)**
- **[<code>GET</code> retcat/info/groups](retcat/GET_retcat_info_groups)**

#### ReTCat detail information functions

- **[<code>GET</code> retcat/resourcequery](retcat/GET_retcat_resourcequery)**
- **[<code>GET</code> retcat/resourceinfo](retcat/GET_retcat_resourceinfo)**
- **[<code>GET</code> retcat/resourcewayback](retcat/GET_retcat_resourcewayback)**

#### Wayback-Machine functions

- **[<code>GET</code> retcat/waybacklink](retcat/GET_retcat_waybacklink)**

### Authentication

- **[<code>GET</code> auth/login](retcat/POST_auth_login)**
- **[<code>GET</code> auth/status](retcat/POST_auth_status)**
- **[<code>GET</code> auth/logout](retcat/POST_auth_logout)**
- **[<code>GET</code> auth/newuser](retcat/POST_auth_newuser)**
- **[<code>GET</code> auth/deactivate](retcat/POST_auth_deactivate)**
- **[<code>GET</code> auth/activate](retcat/POST_auth_activate)**
- **[<code>GET</code> auth/hash](retcat/POST_auth_hash)**

***

## Items

### Item path

    {host}/item/

- **[<code>GET</code> vocabulary/:id](retcat/GET_item_vocabulary_id)**
- **[<code>GET</code> label/:id](retcat/GET_item_label_id)**
- **[<code>GET</code> agent/:id](retcat/GET_item_agent_id)**
- **[<code>GET</code> revision/:id](retcat/GET_item_revision_id)**


***

## Checklist
* ...

***

## Changelog

* ...

***

## FAQ

### What return formats do you support?
The Labeling System API currently returns data in [JSON](http://json.org/ "JSON") format.