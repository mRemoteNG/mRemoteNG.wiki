# Overview
This page will talk about the credential management system developed in [#208](https://github.com/mRemoteNG/mRemoteNG/issues/208). This is a technical document for developers and assumes you know some basics about mRemoteNG.

# Primary Interfaces
## `ICredentialRecord`
This represents a set of credentials (user/domain/password). A credential record should be unique within an instance of mRemoteNG, as determined by its `Id` property. Credentials are also given a `Title`, which serves as a user-friendly name for the credential record.

## `ICredentialRepository`
A credential repository is responsible for providing and managing a collection of `ICredentialRecord` objects. Its purpose is to load and (if applicable) save any credential changes. A repository represents an instance of a specific credential storage strategy. 

It is possible to have several repositories defined and loaded at once with similar or differing implementations. For example, credentials provided by a web service (e.i. LassPass), from a local file (e.i. Xml), and from a database. 

Each repository represents a discrete set of credentials and no single set can be loaded twice. For example, it is possible to load files `C:\cred_1.xml` and `C:\cred_2.xml` simultaneously (provided that they do not contain the same credential records). However, it is not valid to create 2 repositories that both point to `C:\cred_1.xml`.

## `ICredentialRepositoryConfig`
Credential repository configs define the information necessary for saving and loading an `ICredentialRepository`. The construction of an `ICredentialRepository` object may be complex and require more information than is immediately available when the list of configured repositories is loaded. The `ICredentialRepositoryConfig` is an easily serializable object that represents all the generic information that we must know about a repository.



## `ICredentialRepositoryList`
## `ICredentialService`