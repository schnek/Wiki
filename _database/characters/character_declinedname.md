---
title: character_declinedname
type: characterdb
category: C
layout: single_markdown
---

# character_declinedname

Stores declined forms of character names for languages that support grammatical cases.

The table contains five declined forms of a character's first name:

- Genitive
- Dative
- Accusative
- Instrumental
- Prepositional

Supports declined names when ***DeclinedNames = 1*** is enabled in the world configuration.

## Structure

Field                                                   | Type         | Default                       | Comment
------------------------------------------------------- | ------------ | ----------------------------- | ----------------------------------
[guid](#guid)                                           | int(10)      | unsigned NOT NULL             | Character GUID
[genitive](#genitive)                                   | varchar(60)  | NOT NULL DEFAULT              | First name in genitive case
[dative](#dative)                                       | varchar(60)  | NOT NULL DEFAULT              | First name in dative case
[accusative](#accusative)                               | varchar(60)  | NOT NULL DEFAULT              | First name in accusative case
[instrumental](#instrumental)                           | varchar(60)  | NOT NULL DEFAULT              | First name in instrumental case
[prepositional](#prepositional)                         | varchar(60)  | NOT NULL DEFAULT              | First name in prepositional case
[genitive_surname](#genitive_surname)                   | varchar(60)  | NOT NULL DEFAULT              | Surname in genitive case (:forever:)
[dative_surname](#dative_surname)                       | varchar(60)  | NOT NULL DEFAULT              | Surname in dative case (:forever:)
[accusative_surname](#accusative_surname)               | varchar(60)  | NOT NULL DEFAULT              | Surname in accusative case (:forever:)
[instrumental_surname](#instrumental_surname)           | varchar(60)  | NOT NULL DEFAULT              | Surname in instrumental case (:forever:)
[prepositional_surname](#prepositional_surname)         | varchar(60)  | NOT NULL DEFAULT              | Surname in prepositional case (:forever:)

### guid

The character guid from characters table.

### genitive

The character's first name in the genitive case.

### dative

The character's first name in the dative case.

### accusative

The character's first name in the accusative case.

### instrumental

The character's first name in the instrumental case.

### prepositional

The character's first name in the prepositional case.

### genitive_surname

The character's surname in the genitive case. Used :forever: expansion.

### dative_surname

The character's surname in the dative case. Used :forever: expansion.

### accusative_surname

The character's surname in the accusative case. Used :forever: expansion.

### instrumental_surname

The character's surname in the instrumental case. Used :forever: expansion.

### prepositional_surname

The character's surname in the prepositional case. Used :forever: expansion.
