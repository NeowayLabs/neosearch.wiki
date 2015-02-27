# neosearch architecture

NeoSearch is a document-based reverse index, schemaless (at the moment) that supports field searches. The most easy way of explain the internal working is with some examples.

Let's say that we want to create a index called "operating_systems" and index the five documents below for future searches:

Document 1
```json
{
    "id": 1,
    "name": "Unix",
    "family": "unix",
    "year": 1971,
    "kernel": "unix",
    "kernelType": "monolithic",
    "authors": [
        "Ken Thompson", 
        "Dennis Ritchie",
        "Brian Kernighan",
        "Douglas McIlroy",
        "Joe Ossanna"     
    ]
}
```

Document 2
```json
{
    "id": 2,
    "name": "Plan9 From Outer Space",
    "family": "unix",
    "kernel": "plan9",
    "kernelType": "Hybrid",
    "year": 1992,
    "authors": [
        "Ken Thompson",
        "Dennis Ritchie",
        "Rob Pike",
        "Russ Cox",
        "Dave Presotto", 
        "Phil Winterbottom"
    ]
}
```
Document 3
```json
{
    "id": 3,
    "name": "ArchLinux",
    "family": "unix",
    "year": 2002,
    "kernel": "Linux",
    "kernelType": "monolithic",
    "authors": [
        "Judd Vinet"
    ]
}
```
Document 4
```json
{
    "id": 4,
    "name": "Slackware",
    "family": "unix",
    "kernel": "Linux",
    "kernelType": "monolithic",
    "year": 1993,
    "authors": [
        "Patrick Volkerding"
    ]
}
```
Document 5
```json
{
    "id": 5,
    "name": "Windows NT",
    "family": "windows",
    "kernel": "Windows NT",
    "kernelType": "hybrid",
    "year": 1993,
    "authors": [
        "Dave Cutler",
        "Others"
    ]
}
```

We can easily simulate the process of indexing this five documents with the [neosearch-cli](https://bitbucket.org/i4k/neosearch-cli) tool and a bit of manual process.

If we want to create the index located at /data directory. Then, the process/algorithm for create and index the documents is like below:

1. Create a new directory at /data/operating_system;
2. For each document, do the steps below:
    1. Stores the entire document at "/data/operating_system/documents.db" with key = <id of document> and value the entire document; See #1
    2. For each field of document, do the steps below:
        1. Create (if not exists) a database at /data/operating_system/<field name>.idx;
        2. Use an analyzer for create a list of tokens of field value;
        3. For each token, do the steps below:
            1. Verify in the field database if already exists documents indexed for that token: `store.Get("<token name>")`. 
            2. Add the current document ID for the set of ID's for the token. (if this is the first time the token was indexed for this field, then create a array with only the document ID)
            3. Stores this token in the <field>.idx, using the token as key and the array of ID's as value. `store.Set("<token>", [<id1>, <id2>, ...])`

The algorithm above can be summarized in the following shell script:

```bash
mkdir -p /data/operating_system/
neosearch-cli -f ./operating_system.ns
```

When operating_system.ns is the file below:

```
using id.idx mergeset "1" 1;
using name.idx mergeset "unix" 1;
using family.idx mergeset "unix" 1;
using year.idx mergeset 1971 1;
using kernel.idx mergeset "unix" 1;
using kerneltype.idx mergeset "monolithic" 1;
# using a simple analyser/tokenizer
using authors.idx mergeset "ken thompson" 1;
using authors.idx mergeset "ken" 1;
using authors.idx mergeset "thompson" 1;
using authors.idx mergeset "dennis ritchie 1;
using authors.idx mergeset "dennis" 1;
using authors.idx mergeset "ritchie" 1;
using authors.idx mergeset "brian kernighan" 1;
using authors.idx mergeset "brian" 1;
using authors.idx mergeset "kernigham" 1;
using authors.idx mergeset "douglas mcIlroy" 1;
using authors.idx mergeset "douglas" 1;
using authors.idx mergeset "mcIlroy" 1;
using authors.idx mergeset "joe ossanna" 1;
using authors.idx mergeset "joe" 1;
using authors.idx mergeset "ossanna" 1;
using id.idx mergeset "2" 2;
using name.idx mergeset "plan9 from outer space" 2;
using name.idx mergeset "plan9" 2;
using name.idx mergeset "from" 2;
using name.idx mergeset "outer" 2;
using name.idx mergeset "space" 2;
using family.idx mergeset "unix" 2;
using kernel.idx mergeset "plan9" 2;
using kerneltype.idx mergeset "hybrid" 2;
using year.idx mergeset 1992 2;
using authors.idx mergeset "ken thompson" 2;
using authors.idx mergeset "ken" 2;
using authors.idx mergeset "thompson" 2;
using authors.idx mergeset "dennis ritchie 2;
using authors.idx mergeset "dennis" 2;
using authors.idx mergeset "ritchie" 2;
using authors.idx mergeset "rob pike" 2;
using authors.idx mergeset "russ cox" 2;
using authors.idx mergeset "dave presotto" 2;
using authors.idx mergeset "phil winterbottom" 2;

# and so on...
```

# package neosearch

Package neosearch is the main user-interface of the library, with that the user can get/create/update/delete index (index.Index) instances. 