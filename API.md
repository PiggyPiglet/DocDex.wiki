# Brief Summary
DocDex (Documentation Index) is a JSON Web API developed in java, that provides information on javadoc objects from a fuzzy query.

DocDex allows you to retrieve information on types (classes, enums, annotations, interfaces), methods (method, constructors), and fields, via a simple, fast, and powerful API. Such an API could be useful for bots (such as the discord bot example in this repository), custom javadoc sites, utilities, really anything related to javadocs.

There's quite a few things going on behind the scenes. When you first run the app, a config will be generated, where you can set the host, port, MongoDB credentials/settings, and the javadocs that'll be indexed.

On subsequent runs, the program will begin it's indexing process. There's two parts of indexing, population, and storage. Naturally, both of these things, also have two implementations. For population, that's web crawl & flat file, and for storage, it's mongo & flat file. After population, the serialized javadoc objects are passed to a storage mechanism.

## Population

### Web Crawling Population
Web crawling is how indexes are originally generated. The concept is relatively simple (although the implementation really isn't). First all of the types are found on the index, then those individual pages are loaded, and crawled for descriptions, methods, fields, etc. Then, once we've loaded all the types and their explicit methods, we go through every type once again and get its parent types, then apply the parent types' methods to the child type.

This type of population only happens if a flat file doesn't exist for the specific javadoc.

### Flat File Population
Flat file population is no where near as complex as the web crawler, it literally just serializes the objects from a json file via gson.

This type of population only happens if a flat file exists for the specific javadoc.

## Storage

### MongoDB Storage
This is where the magic happens. After population via one of the two previous methods, the mongo storage mechanism will attempt to save it to mongo. Like flat file, this simply stores the objects, however it also has a few extra utility fields for searching purposes. The objects stored in mongo will additionally have an identifier, for unique objects, 3 variations of parameters, an fqn, and the regular name.

This will not happen if a collection for the javadoc already exists.

### Flat File Storage
This storage mechanism works in hand with the flat file population. This simply serializes the javadoc objects to json via gson, and writes it to a file.

This will only happen if there's no file for the javadoc already.

## The Index
The actual index can be accessed from the `/index` route. This route has 4 parameters, 2 optional, and 2 required.
- javadoc: The javadoc you wish to search
- query: The query
- algorithm: Which searching algorithm to use (`DUKE_JARO_WINKLER` by default, no other algorithms yet)
- limit: How many objects will be returned (maximum, not guaranteed, 5 by default, 10 max)

There's a few determinations that the app will make on your query. If it's a simple string, no spaces or special symbols, it'll search the type name index. If it has periods, it'll search the fqn index.

If it has a #, it'll search the method index. There are 6 method indexes. 3 are full params, type params, and name params, and then there are fqn/non fqn variations of each.

Fields are separated via %. This is not convention by javadoc, but I decided to use this symbol because one was needed.
