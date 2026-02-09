### Modèle de données DB

```plantuml
@startuml

package "Modèle du domaine" #DDDDDD {
    entity Question {
        + id auto
        + text string
	+ imageUrl string
	+ options \[string]
	+ correctanswer string
	+ category relation Category [*-*]
	+ stats relation Stats [1-1]
    }

    entity Category {
        + id auto
        + nom string
    }

    entity Stats {
        + id auto
        + askedNb int
	+ correctNb int
	+ correctRate double
    }
}
@enduml
```

