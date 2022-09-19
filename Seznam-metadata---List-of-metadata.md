| Content type | Field label                    | Field id                      | Field type                           |
|--------------|--------------------------------|-------------------------------|--------------------------------------|
| Serial       | Category                       | field_category                | Entity reference                     |
|              | Department                     | field_department              | Entity reference                     |
|              | Department FF MU               | field_department_mu           | Entity reference                     |
|              | Description                    | field_description             | Double Field                         |
|              | DOI registrant                 | field_doi_registrant          | Text (plain)                         |
|              | ISSN                           | field_issn                    | Text (plain)                         |
|              | Language                       | field_language                | Entity reference                     |
|              | Moving wall                    | field_moving_wall             | Number (integer)                     |
|              | Next serial                    | field_next_series             | Entity reference                     |
|              | Note                           | field_note                    | Double Field                         |
|              | Path (ME)                      | field_path                    | Text (plain)                         |
|              | Periodicity                    | field_periodicity             | Text (plain)                         |
|              | Persistent identifier (handle) | field_handle                  | Text (plain)                         |
|              | Previous serial                | field_previous_series         | Entity reference                     |
|              | Publication year (from)        | field_publication_year_from   | Text (plain)                         |
|              | Publication year (to)          | field_publication_year_to     | Text (plain)                         |
|              | Publisher                      | field_publisher               | Text (plain)                         |
|              | Rights holder                  | field_rights_holder           | Text (plain)                         |
|              | Rights License                 | field_rights                  | Entity reference                     |
|              | Serial type                    | field_serial_type             | List (text)                          |
|              | Series                         | field_series                  | Custom field type: Triple field      |
|              | Title                          | field_title_main              | Double Field                         |
|              | Title variant main             | field_titles                  | Custom field type: Triple field      |
|              | Topic                          | field_topic                   | Entity reference                     |
|              | Variant title                  | field_variant_title           | Double Field                         |
|              | Website                        | field_home_url                | Link                                 |
|              |                                |                               |                                      |
| Volume       | Member of                      | field_member_of               | Entity reference                     |
|              | Member of (including virtual)  | field_member_of_all           | Entity reference                     |
|              | Note                           | field_note                    | Double Field                         |
|              | Path (ME)                      | field_path                    | Text (plain)                         |
|              | Persistent identifier (handle) | field_handle                  | Text (plain)                         |
|              | Years                          | field_years                   | Double Field                         |
|              |                                |                               |                                      |
| Issue        | BibType                        | field_bibtype                 | List (text)                          |
|              | Department                     | field_department              | Entity reference                     |
|              | Department FF MU               | field_department_mu           | Entity reference                     |
|              | ISBN                           | field_isbn                    | Text (plain)                         |
|              | ISSN                           | field_issn                    | Text (plain)                         |
|              | Issue name variant             | field_issue_name_variant      | Text (plain)                         |
|              | Issue title                    | field_issue_title             | Double Field                         |
|              | Link description               | field_link_description        | Text (plain)                         |
|              | Link to virtual                | field_link_to_virtual         | Entity reference                     |
|              | Member of                      | field_member_of               | Entity reference                     |
|              | Member of (including virtual)  | field_member_of_all           | Entity reference                     |
|              | Note                           | field_note                    | Double Field                         |
|              | Page size                      | field_page_size               | Double Field                         |
|              | Path (ME)                      | field_path                    | Text (plain)                         |
|              | PDF origin                     | field_pdf_origin              | Entity reference                     |
|              | Persistent identifier (handle) | field_handle                  | Text (plain)                         |
|              | Publication date               | field_publication_date        | Date                                 |
|              | Publication year               | field_publication_year_actual | Text (plain)                         |
|              | Rights License                 | field_rights                  | Entity reference                     |
|              | Status                         | field_status                  | Entity reference                     |
|              | Topic                          | field_topic                   | Entity reference                     |
|              | Virtual                        | field_virtual                 | Boolean                              |
|              | Year                           | field_publication_year        | Text (plain)                         |
|              |                                |                               |                                      |
| Article      | Abstract(s)                    | field_description             | Double Field                         |
|              | Author                         | field_author                  | Entity reference                     |
|              | Body                           | body                          | Text (formatted, long, with summary) |
|              | Contributor                    | field_contributor             | Typed Relation                       |
|              | Department                     | field_department              | Entity reference                     |
|              | Department FF MU               | field_department_mu           | Entity reference                     |
|              | DOI                            | field_doi                     | Text (plain)                         |
|              | Embargo end date               | field_embargo_end_date        | Date                                 |
|              | Extent                         | field_pagination              | Double Field                         |
|              | External content               | field_external_content        | Link                                 |
|              | Handle                         | field_handle                  | Text (plain)                         |
|              | Keywords                       | field_keywords                | Typed Relation                       |
|              | Language                       | field_language                | Entity reference                     |
|              | Member of                      | field_member_of               | Entity reference                     |
|              | Member of (including virtual)  | field_member_of_all           | Entity reference                     |
|              | Note                           | field_note                    | Double Field                         |
|              | Pagination (from)              | field_pagination_from         | Number (integer)                     |
|              | Parts                          | field_parts                   | Parts                                |
|              | Path (ME)                      | field_path                    | Text (plain)                         |
|              | PDF origin                     | field_pdf_origin              | Entity reference                     |
|              | References                     | field_references              | Text (plain, long)                   |
|              | Related document               | field_related_document        | Entity reference                     |
|              | Reviewed work                  | field_reviewed_work           | Text (plain, long)                   |
|              | Rights access                  | field_rights_access           | Entity reference                     |
|              | Rights holder                  | field_rights_holder           | Text (plain)                         |
|              | Rights License                 | field_rights                  | Entity reference                     |
|              | Section                        | field_section                 | Entity reference                     |
|              | Summary language               | field_summary_language        | Entity reference                     |
|              | Title                          | field_title_main              | Double Field                         |
|              | Title (transliterated)         | field_title_transliterated    | Text (plain, long)                   |
|              | Topic                          | field_topic                   | Entity reference                     |
|              | Type                           | field_type                    | Entity reference                     |
|              | Variant title                  | field_variant_title           | Double Field                         |
|              | Warning                        | field_warning                 | Text (plain, long)                   |
|              |                                |                               |                                      |
| Book series  | Category                       | field_category                | Entity reference                     |
|              | Department                     | field_department              | Entity reference                     |
|              | Department FF MU               | field_department_mu           | Entity reference                     |
|              | Description                    | field_description             | Double Field                         |
|              | Handle                         | field_handle                  | Text (plain)                         |
|              | Homepage section               | field_section                 | Entity reference                     |
|              | ISSN                           | field_issn                    | Text (plain)                         |
|              | Language                       | field_language                | Entity reference                     |
|              | Member of                      | field_member_of               | Entity reference                     |
|              | Model                          | field_model                   | Entity reference                     |
|              | Moving wall                    | field_moving_wall             | Number (integer)                     |
|              | Note                           | field_note                    | Double Field                         |
|              | Path (ME)                      | field_path                    | Text (plain)                         |
|              | Publication year (from)        | field_publication_year_from   | Text (plain)                         |
|              | Publication year (to)          | field_publication_year_to     | Text (plain)                         |
|              | Publisher                      | field_publisher               | Text (plain)                         |
|              | Rights Holder                  | field_rights_holder           | Text (plain)                         |
|              | Rights License                 | field_rights                  | Entity reference                     |
|              | Title                          | field_title_main              | Double Field                         |
|              | Topic                          | field_topic                   | Entity reference                     |
|              | Variant title                  | field_variant_title           | Double Field                         |
|              | Warning                        | field_warning                 | Text (plain, long)                   |
|              |                                |                               |                                      |
| Book         | Aleph SYSNO                    | field_sysno                   | Text (plain)                         |
|              | Author                         | field_author                  | Entity reference                     |
|              | Author (corporate)             | field_author_corporate        | Entity reference                     |
|              | Bibliographic citation         | field_citation                | Text (plain, long)                   |
|              | BibType                        | field_bibtype                 | List (text)                          |
|              | Contributor                    | field_contributor             | Typed Relation                       |
|              | Department                     | field_department              | Entity reference                     |
|              | Department FF MU               | field_department_mu           | Entity reference                     |
|              | Description                    | field_description             | Double Field                         |
|              | DOI                            | field_doi                     | Text (plain)                         |
|              | Edition                        | field_edition                 | Text (plain)                         |
|              | Embargo end date               | field_embargo_end_date        | Date                                 |
|              | Event                          | field_event                   | Text (plain)                         |
|              | Extent                         | field_extent                  | Text (plain)                         |
|              | External content               | field_external_content        | Link                                 |
|              | Handle                         | field_handle                  | Text (plain)                         |
|              | ISBN                           | field_isbn                    | Text (plain)                         |
|              | Language                       | field_language                | Entity reference                     |
|              | Link description               | field_link_description        | Text (plain)                         |
|              | Link to virtual                | field_link_to_virtual         | Entity reference                     |
|              | Member of                      | field_member_of               | Entity reference                     |
|              | Member of (including virtual)  | field_member_of_all           | Entity reference                     |
|              | Note                           | field_note                    | Double Field                         |
|              | Page size                      | field_page_size               | Double Field                         |
|              | Path (ME)                      | field_path                    | Text (plain)                         |
|              | PDF origin                     | field_pdf_origin              | Entity reference                     |
|              | Place of publication           | field_publication_place       | Text (plain)                         |
|              | Project number                 | field_project_number          | Text (plain)                         |
|              | Publication year (number only) | field_publication_year        | Text (plain)                         |
|              | Publisher                      | field_publisher               | Text (plain)                         |
|              | References                     | field_references              | Text (plain, long)                   |
|              | Related documents              | field_related_document        | Entity reference                     |
|              | Rights access                  | field_rights_access           | Entity reference                     |
|              | Rights holder                  | field_rights_holder           | Text (plain)                         |
|              | Rights License                 | field_rights                  | Entity reference                     |
|              | Series                         | field_book_series             | Double Field                         |
|              | Series number                  | field_series_number           | Text (plain)                         |
|              | Status                         | field_status                  | Entity reference                     |
|              | Subject keywords               | field_subject_keywords        | Typed Relation                       |
|              | Subject PHNK                   | field_subject_phnk            | Typed Relation                       |
|              | Title                          | field_title_main              | Double Field                         |
|              | Title (transliterated)         | field_title_transliterated    | Text (plain, long)                   |
|              | Topic                          | field_topic                   | Entity reference                     |
|              | Variant title                  | field_variant_title           | Double Field                         |
|              | Warning                        | field_warning                 | Text (plain, long)                   |
|              | Year of publication            | field_publication_year_text   | Text (plain)                         |
|              |                                |                               |                                      |
| Chapter      | Author                         | field_author                  | Entity reference                     |
|              | Contributor                    | field_contributor             | Typed Relation                       |
|              | Department                     | field_department              | Entity reference                     |
|              | Department FF MU               | field_department_mu           | Entity reference                     |
|              | Description                    | field_description             | Double Field                         |
|              | DOI                            | field_doi                     | Text (plain)                         |
|              | Embargo end date               | field_embargo_end_date        | Date                                 |
|              | Extent                         | field_pagination              | Double Field                         |
|              | External content               | field_external_content        | Link                                 |
|              | Handle                         | field_handle                  | Text (plain)                         |
|              | Chapter number                 | field_chapter_number          | Text (plain)                         |
|              | Keywords                       | field_keywords                | Typed Relation                       |
|              | Language                       | field_language                | Entity reference                     |
|              | Link to virtual                | field_link_to_virtual         | Entity reference                     |
|              | Member of                      | field_member_of               | Entity reference                     |
|              | Member of (including virtual)  | field_member_of_all           | Entity reference                     |
|              | Note                           | field_note                    | Double Field                         |
|              | Pagination (from)              | field_pagination_from         | Number (integer)                     |
|              | Parts                          | field_parts                   | Parts                                |
|              | Path (ME)                      | field_path                    | Text (plain)                         |
|              | PDF origin                     | field_pdf_origin              | Entity reference                     |
|              | References                     | field_references              | Text (plain, long)                   |
|              | Related document               | field_related_document        | Entity reference                     |
|              | Reviewed work                  | field_reviewed_work           | Text (plain, long)                   |
|              | Rights access                  | field_rights_access           | Entity reference                     |
|              | Rights License                 | field_rights                  | Entity reference                     |
|              | Section                        | field_section                 | Entity reference                     |
|              | Summary language               | field_summary_language        | Entity reference                     |
|              | Title                          | field_title_main              | Double Field                         |
|              | Title (transliterated)         | field_title_transliterated    | Text (plain, long)                   |
|              | Topic                          | field_topic                   | Entity reference                     |
|              | Type                           | field_type                    | Entity reference                     |
|              | Variant title                  | field_variant_title           | Double Field                         |
|              | Warning                        | field_warning                 | Text (plain, long)                   |
|              |                                |                               |                                      |
| Author       | Author ID                      | field_author_id               | Entity reference                     |
|              | Identifier                     | field_identifier              | Text (plain)                         |
|              | Name (structured)              | field_name_structured         | Name                                 |
|              | Name (transliterated)          | field_name_transliterated     | Text (plain)                         |
|              | Preferred                      | field_preferred               | Boolean                              |
|              |                                |                               |                                      |
| Author ID    | Birth date                     | field_birth_date              | Text (plain)                         |
|              | Death date                     | field_death_date              | Text (plain)                         |
|              | Description                    | field_author_description      | Text (plain, long)                   |
|              | MU UČO                         | field_mu_uco                  | Text (plain)                         |
|              | Note                           | field_author_note             | Text (plain, long)                   |
|              | ORCID                          | field_orcid                   | Text (plain)                         |
|              | Origin                         | field_origin                  | Text (plain)                         |
|              | Profession                     | field_profession              | Text (plain)                         |
|              | ResearcherID                   | field_researcherid            | Text (plain)                         |
|              |                                |                               |                                      |