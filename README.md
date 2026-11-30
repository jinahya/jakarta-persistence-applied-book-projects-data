# jakarta-persistence-applied-book-projects-data

The Jakarta Data and Spring Data projects of *Jakarta Persistence Applied*, `*-jakarta-data` and `*-spring-data`, each
a git submodule, at the commits the book is written against. They are repositories over the Jakarta Persistence
mappings of the `*-persistence` projects, which are in
[`jakarta-persistence-applied-book-projects`](https://github.com/jinahya/jakarta-persistence-applied-book-projects).

| Project | What |
|---|---|
| [`db2-sample-database-jakarta-data`](https://github.com/jinahya/db2-sample-database-jakarta-data) | Jakarta Data for the IBM Db2 SAMPLE database |
| [`db2-sample-database-spring-data`](https://github.com/jinahya/db2-sample-database-spring-data) | Spring Data for the IBM Db2 SAMPLE database |
| [`heads-of-governments-jakarta-data`](https://github.com/jinahya/heads-of-governments-jakarta-data) | Jakarta Data for the heads-of-governments database |
| [`heads-of-governments-spring-data`](https://github.com/jinahya/heads-of-governments-spring-data) | Spring Data for the heads-of-governments database |
| [`imdb-non-commercial-datasets-jakarta-data`](https://github.com/jinahya/imdb-non-commercial-datasets-jakarta-data) | Jakarta Data for the IMDb non-commercial datasets, a sample each reader builds |
| [`imdb-non-commercial-datasets-spring-data`](https://github.com/jinahya/imdb-non-commercial-datasets-spring-data) | Spring Data for the IMDb non-commercial datasets, a sample each reader builds |
| [`mysql-sakila-jakarta-data`](https://github.com/jinahya/mysql-sakila-jakarta-data) | Jakarta Data for the MySQL Sakila Sample Database |
| [`mysql-sakila-spring-data`](https://github.com/jinahya/mysql-sakila-spring-data) | Spring Data for the MySQL Sakila Sample Database |
| [`oracle-sample-schemas-jakarta-data`](https://github.com/jinahya/oracle-sample-schemas-jakarta-data) | Jakarta Data for the Oracle Database Sample Schemas |
| [`oracle-sample-schemas-spring-data`](https://github.com/jinahya/oracle-sample-schemas-spring-data) | Spring Data for the Oracle Sample Database schemas |
| [`postgresql-demodb-jakarta-data`](https://github.com/jinahya/postgresql-demodb-jakarta-data) | Jakarta Data for the PostgreSQL Demonstration Database |
| [`postgresql-demodb-spring-data`](https://github.com/jinahya/postgresql-demodb-spring-data) | Spring Data for the PostgreSQL Demonstration Database |
| [`sqlserver-samples-jakarta-data`](https://github.com/jinahya/sqlserver-samples-jakarta-data) | Jakarta Data for Microsoft SQL Server Sample Databases |
| [`sqlserver-samples-spring-data`](https://github.com/jinahya/sqlserver-samples-spring-data) | Spring Data for Microsoft SQL Server Sample Databases |

## The parent POM

`pom.xml`, at the top of this repository, is `io.github.jinahya:jakarta-persistence-applied-book-projects-data`, the
parent of every project here, on `io.github.jinahya:jinahya-parent`.

```
io.github.jinahya:jinahya-parent
└── io.github.jinahya:jakarta-persistence-applied-book-projects-data
    ├── db2-sample-database-jakarta-data       on the Jakarta EE BOM
    ├── db2-sample-database-spring-data        on Spring Boot
    ├── heads-of-governments-jakarta-data      on Quarkus
    ├── heads-of-governments-spring-data       on Spring Boot
    ├── imdb-non-commercial-datasets-jakarta-data   on Quarkus
    ├── imdb-non-commercial-datasets-spring-data    on Spring Boot
    ├── mysql-sakila-jakarta-data              on the Jakarta EE BOM
    ├── mysql-sakila-spring-data               on Spring Boot
    ├── oracle-sample-schemas-jakarta-data     on the Jakarta EE BOM
    ├── oracle-sample-schemas-spring-data      on Spring Boot
    ├── postgresql-demodb-jakarta-data         on the Jakarta EE BOM
    ├── postgresql-demodb-spring-data          on Spring Boot
    ├── sqlserver-samples-jakarta-data         on the Jakarta EE BOM
    └── sqlserver-samples-spring-data          on Spring Boot
```

The `*-persistence` projects have a parent of their own, `jakarta-persistence-applied-book-projects`, the `pom.xml` of
the repository of the same name.

### Why a parent of their own

Each project is on a platform, Spring Boot, Quarkus or the Jakarta EE BOM, and takes every version its platform
manages. A version a parent manages wins over the platform's, since an imported bill of materials only fills what is
not managed yet; so this parent imports no platform, and manages only what no platform does.

### What it holds

- **Properties:** the version of each platform, which a project imports itself
  (`${version.org.springframework.boot}`, `${version.io.quarkus.platform}`, `${version.jakarta.jakartaee-bom}`, ...),
  and the versions of the libraries and the JDBC drivers, which a project on the Jakarta EE BOM manages with them; the
  compiler's `target`, `release` and `parameters`.
- **`dependencyManagement`:** `jinahyaee-bom-11` (the `jinahya-persistence-*-11` artifacts),
  `jinahya-object-randomizer` and Podam, which no platform manages.
- **`pluginManagement`:** the compiler, surefire and failsafe versions.
- **`build/plugins`:** the enforcer rules every project has: Java 25 and existing profile ids.

A project keeps the compiler's `source` (17 or 25), its platform's import, its own rules (dependency convergence) and
the configuration of the plugins it runs.

The versions follow `PROJECTS_VERSIONS.asciidoc` of the book's repository; change them there and here together.

## Building

A project finds the parent at its default `relativePath`, `../pom.xml`, so a clone with its submodules builds a project
without installing the parent first; a project cloned alone takes it from the local repository, installed from a clone
of this repository with `./mvnw install`. The profile `all` builds the parent and every project here in one reactor:

```shell
$ ./mvnw -Pall install
```

A project depends on the `-SNAPSHOT` of its `*-persistence` project, which is not on Maven Central; install that first,
from `jakarta-persistence-applied-book-projects`. The parent was a repository of its own,
[`jakarta-persistence-applied-data-parent`](https://github.com/jinahya/jakarta-persistence-applied-data-parent), until
`b03f497`.

## Cloning

```shell
$ git clone --recurse-submodules https://github.com/jinahya/jakarta-persistence-applied-book-projects-data.git
```

## License

[Apache License 2.0](LICENSE)
