# Introduction #

Extends [cwm-db](CwmDb) to include methods for invoking Hibernate Search across your database.

# Dependencies #

  * [cwm-db](CwmDb)
  * [cwm-base](CwmBase)
  * Hibernate Search
  
# Details #

`ISearchBuilder` and `HibernateSearchProvider` are a pair analogous to cwm-db's QueryBuilder and HibernateProvider, but allow for full-text search queries rather than only SQL queries.

Build your faceted search with Hibernate Search's `QueryBuilder` in a class that implements `ISearchBuilder`, then you can use `HibernateSearchProvider` to use the results in, for example, a `DataView`.
