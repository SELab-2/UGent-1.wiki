# Bestandsstructuur

```
+ path/to/file.extension
```
> Dit bestand is verplicht aanwezig

```
+ path/to/folder/*.extension
```
> Deze folder bevat enkel bestanden met de aangeduide extension

```
~ path/to/file.extension
~ .extension
```

> dit bestand / deze extensie is toegelaten maar niet verplicht

```
- path/to/file.extension
```
> dit bestand is niet toegestaan

```
- path/to/folder/*.extension
```
> Deze extension is niet toegstaan in de folder path/to/folder

# Response backend

Eens een submission is ingediend, antwoord de server met een JSON-response met feedback:

```
{
    'succes': 0,
    0: [],
    1: [],
    2: [],
    3: []
}

> succes kan 0 zijn (Alle bestanden kloppen) of een 1 (Er zijn fouten bij de indiening)
> 0 kan
```
