# EXAMPLE Starwars: Translating mappings online for Javascript and a set of CSV files (assuming that you have npm and node or docker installed

# Mappings: https://raw.githubusercontent.com/fpriyatna/mapping-translator/master/examples/starwars/mappings6.ttl

# Queries
## Q01: To query the hero in every episode
```
{
  ListHeroes {
    episode {
      identifier
      code
    }
    hero {
      identifier
      name
    }
  }
}
```

## Q02: to query for the ID and friends of R2-D2
```
{
  ListCharacter(name: "R2 D2") {
    identifier
    name
    friends {
      identifier
      charid
      friendId
    }
  }
}
```

## Q03: to query for Luke Skywalker directly, using his ID
```
{
  ListCharacter(identifier: "http://starwars.mappingpedia.linkeddata.es/character/1000") {
    name
  }
}
```

## Q04: to query for both Luke and Leia
```
query FetchLukeAndLeiaAliased {
  luke: ListCharacter(identifier: "http://starwars.mappingpedia.linkeddata.es/character/1000") {
    name
  }
  leia: ListCharacter(identifier: "http://starwars.mappingpedia.linkeddata.es/character/1003") {
    name
  }
}
```

## Q05: to verify that R2-D2 is a droid
```
{
  ListCharacter(name: "R2 D2") {
    identifier
    name
    type(name: "Droid") {
      identifier
      name
    }
  }
}
```

## Q06: to verify that the hero of episode Empire is a human
```
{
  ListHeroes {
    identifier
    hero {
      identifier
      name
      type(name: "Human") {
        identifier
        name
      }
    }
    episode(code: "Empire") {
      identifier
      code
    }
  }
}
```