# EXAMPLE Starwars: Translating mappings online for Javascript and a set of CSV files (assuming that you have npm and node or docker installed

# Mappings: https://raw.githubusercontent.com/fpriyatna/mapping-translator/master/examples/starwars/mappings6.ttl

# Queries
## Q01: To query the hero in every episode
### GraphQL Query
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
### GraphQL Query Result
```
{
  "data": {
    "listHeroes": [
      {
        "episode": [
          {
            "identifier": "http://starwars.mappingpedia.linkeddata.es/episode/4",
            "code": "NewHope"
          }
        ],
        "hero": [
          {
            "identifier": "http://starwars.mappingpedia.linkeddata.es/character/2001",
            "name": "R2 D2"
          }
        ]
      },
      {
        "episode": [
          {
            "identifier": "http://starwars.mappingpedia.linkeddata.es/episode/5",
            "code": "Empire"
          }
        ],
        "hero": [
          {
            "identifier": "http://starwars.mappingpedia.linkeddata.es/character/1000",
            "name": "Luke Skywalker"
          }
        ]
      },
      {
        "episode": [
          {
            "identifier": "http://starwars.mappingpedia.linkeddata.es/episode/6",
            "code": "Jedi"
          }
        ],
        "hero": [
          {
            "identifier": "http://starwars.mappingpedia.linkeddata.es/character/2001",
            "name": "R2 D2"
          }
        ]
      }
    ]
  }
}
```
### Resulting SQL Query
```
SELECT
  "listHeroes"."episodeid" || "listHeroes"."charid" AS "epi#cha",
  "episode"."id" AS "episode__id",
  'http://starwars.mappingpedia.linkeddata.es/episode/' || "episode".id || '' AS "episode__identifier",
  "episode"."code" AS "episode__code",
  "hero"."id" AS "hero__id",
  'http://starwars.mappingpedia.linkeddata.es/character/' || "hero".id || '' AS "hero__identifier",
  '' || "hero".fname || ' ' || "hero".lname || '' AS "hero__name"
FROM heroes "listHeroes"
LEFT JOIN episodes "episode" ON "listHeroes".episodeid = "episode".id
LEFT JOIN characters "hero" ON "listHeroes".charid = "hero".id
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