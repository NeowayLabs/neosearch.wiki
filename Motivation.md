# Motivation

To understand the motivation of NeoSearch's creation, we need a bit of info about the project [Lucene](http://lucene.apache.org/) and the data model that it don't work.

Lucene and SOLR was used internally at [Neoway](http://www.neoway.com.br) for more than five years and at that time it was the only mature tech for full text search on the market. When we had only one main index, which stored all the search information, the SOLR solved our problem very well. But as the company grew, and the information captured by our robots became more structured, the flat characteristic of Lucene / SOLR began not solve correctly. In short, Lucene was not designed to JOIN between different indices. All current solutions to this problem, both in SOLR and ElasticSearch are workarounds to solve a problem in an architecture that does not solve that. At first we tried to arrange the information in separated indices and use the "join" syntax available in SOLR-4 to search relations between them, but in this way we completely [lost the ability to scale horizontally](https://wiki.apache.org/solr/DistributedSearch#line-38). The actual solution presented for this by SOLR and ELK is the parent-child relationship between documents. This is a better approach, but in the same way the index doesn't scale correctly across shards. Some problems are:

* The child documents are always stored in the same shard of parent documents;
* All of map of parent and child IDs are stored in memory (docIdSize * NParentWithChild + TotalOfChildRelations * 8 bytes);
* Child document is limited to have only one parent;

To explain this limitations think in the following example of indexing USA population and companies:

Imagine we have a index called "people" that have 310 millions entries and we have other index called "company" that have 31.6 millions entries. The company index have a relationship with the people index by the "partner" field and "employ" field. 

* Each company have one or more partners in the people index;
* Each company have zero or more employees in the people index;

Using the solution available using Lucene indices, we have to first index the parent documents, in this case "company" documents, and then index two others indices for people. The first for index the partners and the other for index the employees. For each partner, we will index in the "people_partner" index specifying the correct company parent. And, for each employee people we will index in the "people_employee" index specifying the parent company document.

* So, the first problem that arise is that we will end with irregular shards. The size (MEM, CPU, Disk, etc) needed by the shard machines isn't predictable. But this is not critical because we can solve with tools like AWS auto-scaling. 

* Other problem is that for each relationship with people index, You will need replicate the information in another index (like partner_people, employee_people, former_employee_people, etc).

* If the information of one entry in the people index change, we will need to update this information in every "people like" index. **Critical** in our data model.

* For each parent-child relationship, ELK will maintain the parent IDs (in string format) and child IDs (8 bytes per ID) for each relation in memory and this can be a serious problem if the parent index have a lot of relations. In the case above is ~ **4.75 GB** for the average of 3 partners and 3 employee per company.

This is only a example that shows that relationships is a big problem in the current search solutions. In the business intelligence field, we need cross a lot of information between each other to find patterns, trends, frauds, etc, and duplicate all of that information inside the indices isn't a option. We know that search engines aren't relational databases, but manage relationships in reverse index is crucial today and for this reason ElasticSearch and SOLR supports workarounds for this.

NeoSearch was born with all of that in mind. We seek for a reverse index solution that manage relationships efficiently.
