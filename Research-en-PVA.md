# 1 Inleiding
Voor onze stage gaan wij binnen 13-14 weken een mobiele applicatie maken voor het reserveren van laadpalen op kantoor. Dit gaan wij doen met behulp van Kotlin Multi Platform, met Shared Logic, en Native UI.

## 1.1 Opdracht

Onze opdracht wordt het maken van een reservatiesysteem voor de laadpalen van elektrische auto's op kantoor. Daar behoren een aantal functionaliteiten bij. Om te beginnen moeten gebruikers een account kunnen aanmaken en inloggen.   

De volgende belangrijke feature is dat gebruikers snel een tijdslot kunnen reserveren, dit kunnen ze doen op de reservatiepagina door een tijdslot aan te duiden. Ook moeten gebruikers hun huidige reservaties kunnen bekijken. 

Er gaat ook een optie komen om het verloop van je laadbeurt te bekijken. Ook moet er een mogelijkheid komen voor custom reservaties aan te maken. Een iets minder prioritaire feature is een leveling systeem, voor “goed” gedrag krijg je punten en voor “slecht” gedrag verlies je punten, met het leveling systeem kan je nieuwe features unlocken, bijvoorbeeld je kan langer op voorhand reserveren, of je unlocked een “ruil” functie, om reservaties te ruilen met iemand.

De focus van onze opdracht ligt bij het reservatie gedeelte van de applicatie.


# 2 Technologiëen

In deze sectie gaan we de keuzes van technologieën bespreken die wij gaan gebruiken gedurende ons project. 

## 2.1 KMP vs Flutter
[Source 1](https://www.linkedin.com/pulse/flutter-vs-kotlin-multiplatform-mobile-kmm-which-one-should-onalo-dbewf#:~:text=Flutter%3A%20Flutter%20supports%20both%20Android,lies%20in%20mobile%20app%20development.)

Flutter en Kotlin worden beide gebruikt voor cross-platform applicatie ontwikkeling, waar flutter gebruik maakt van Dart, maakt KMP gebruik van Kotlin.

### 2.1.1 Architectuur
Flutter maakt gebruik van een "reactive" framework, waar een volledige UI opnieuw wordt getekend wanneer een "state" veranderd. KMP bied een iets uitgebreider platform aan, je kan business logica, data models, networking code, etc delen. Niet alleen dat, maar je kan ook nog Native UI maken.

Kotlin multiplatform maakt gebruik van de kotlin/native compiler om de kotlin code om te zetten naar native machine code. Om dit verder uit te leggen kan het misschien handig zijn om te begrijpen hoe een native mobiele applicatie werkt.

<img width="900" alt="image" src="https://github.com/ChargeHub-Stage/Charge-Hub/assets/91123328/f7bda7b4-e7bf-45b2-8319-90c37058ff53">

Voor een native android applicatie kun je hierboven een schema zien van de compile steps om uit te komen op een draaiende applicatie. We beginnen met een android project geschreven met kotlin. Dit project gaan we compilen met de kotlin/jvm compiler, deze produceert java bytecode waardoor de kotlin code op de jvm kan draaien. Elk platform (android & iOS) heeft zijn eigen platform specifieke bytecode, en deze komt in android's geval van het compilen van de java bytecode. Als laatste heeft elke cpu een verschillende architectuur en dus ook een verschillende instruction set, hierdoor gaan we de platform specifieke bytecode nog een laatste keer compilen naar machine code. Deze machine code kan dan op de hardware runnen.

Voor een iOS applicatie ziet het process er gelijkaardig uit. iOS gebruikt swift om een native applicatie te maken. De swift programmeer taal is gebaseerd op objective-C, de voorganger van swift. Objective-C is een programmeer taal gemaakt door apple, en werd voor swift gebruikt om alles binnen apple te maken. Objective-C was gebaseerd op C en C++, en compiled met een llvm compiler. Bij extensie werkt swift met een gelijkaardige compiler, hierdoor zijn objective-C en swift interoparable, dit wil zeggen dat objective-C en swift in dezelfde code-base kunnen werken. Het process om een swift project draaien op een apparaat begint door het project te compilen naar iOS specifieke bytecode. Hierna wordt de bytecode opnieuw gecompiled, deze keer naar de architecture specifieke machine code. Het verschil met hoe android compiled is dat android eerst nog hun kotlin code moet compilen naar java bytecode, dit is omdat kotlin ontworpen is als een verbeterde java, en dus java code zou moeten vervangen.

Wat is nu het verschil tussen het native compilatie process en het kotlin multiplatform compile process. Voor kotlin multiplatform is dit process erg simpel, het project wordt door de compiler rechtstreeks naar platform specifieke bytecode gecompiled. Wanneer je zoals ons werkt met native UI, dan wordt deze gecompiled door de native compilers. Een probleem duikt op wanneer we native libraries willen gebruiken. Gelukkig heeft jetbrains dit geanticipeerd, kotlin is namelijk ook interoperable met objective-C. Niet alleen dat maar kotlin heeft ook syntax: expect, actual, dit zorgt ervoor dat je native libraries in shared kotlin code kunt gebruiken. 

Zoals ik daarnet al vermelde, kotlin is interoperable met objective-C. Dit is ook hoe kotlin multiplatform libraries werken. Stel je voor je wilt een library maken voor een functionaliteit die je veel gebruikt. Het probleem is, kotlin en swift hebben andere syntax, en soms ook een andere manier van werken. Neem nu bijvoorbeeld concurrency, in swift werkt dit met async await, terwijl kotlin werkt met coroutines. Interoperability to the rescue, omdat zowel swift als kotlin samen kunnen werken met objective-C kunnen we hiermee een library maken die voor zowel kotlin als swift werkt.  

### 2.1.2 Development Environment
Flutter bied een goede omgeving aan, je kan hotreloaden zodat je niet je applicatie moet herstarten om de veranderingen te zien, dit kan uiteraard een hoop tijd uitsparen. KMP is ge-integreerd in Android Studio, wat enorm hard lijkt op IntelIJ van Jetbrains, dit zorgt voor een heel bekende omgeving.

### 2.1.3 Performance
Flutter heeft over het algemeen een redelijk goede performance aangezien de code meteen gecompileerd wordt naar de native code. Als je werkt met complexere UI's dan zul je waarschijnlijk wel nog extra optimalisaties moeten toevoegen.

KMP deelt de business logica, over het algemeen heeft dit geen grote impact op de performance, de platform specifieke UI zorgt ervoor dat de app een goede performance heeft.

### 2.1.4 Complexere UI's
Flutter is een goede keuze voor complexe UI, aangezien het een goede library bevat met veel customisable widgets. KMP kan ook goed gebruikt worden voor complexe UI, maar is vooral handiger wanneer de UI echt specifiek native moet zijn.



## 2.2 Shared Logic, Native UI

Wij hebben gekozen voor de optie van shared logic en native UI omdat hier veel meer support voor is, het is veel makkelijker om artikelen/tutorials te vinden over dit onderwerp. Ook is het een voordeel dat we nu voor beide native libraries kunnen gebruiken. Compose multiplatform is ook nog nieuw en is op dit moment nog in alpha. 

## 2.3 Dependency Injection

Voor de dependency injection gaan we het [Koin](https://insert-koin.io/) framework gebruiken. Dit is over het algemeen een heel goed framework, en wordt ook veel gebruikt. Het ondersteunt ook Native UI in Kotlin Multi-Platform.

## 2.4 View Models

Voor shared view models gaan wij een library gebruiken genaamd [KMP-ObservableViewModel](https://github.com/rickclephas/KMM-ViewModel). Dit is een zeer goed gedocumenteerde library die ervoor zorgt dat we de viewmodels tussen iOS en Android kunnen delen. De reden dat we voor dit gekozen hebben is omdat er zeer goede documentatie voor is, en ook zijn er artikelen over te vinden, over het algemeen lijkt dit ook een zeer goed onderhouden library te zijn.

### Implementation

In deze sectie gaan we uitleggen hoe je het KMM ViewModel systeem implementeert zodat je 1 shared viermodel en state kan hebben.
Om te beginnen ga je je viermodel aanmaken in de Shared folder, het maakt niet uit waar precies, zolang je dit maar in de Shared folder doet onder de Kotlin subfolder. Die class laat je dan de KMMViewModel class extenden. 


```kotlin 
class MyTestViewModel : KMMViewModel()
```

Om dit te kunnen accessen in Swift, voor iOS, maak je een file aan in je iOS App source set. Die noem je "KMMViewModel", dit is een swift file. In die file voeg je dit toe.

```swift 
import KMMViewModelCore
import Shared

extension Kmm_viewmodel_coreKMMViewModel: KMMViewModel { }
```


Dit gaat er voor zorgen dat je je view models kan accessen in swift. Wanneer dit gedaan is, maak je een State data class aan, ook dit gebeurd in de **Shared** folder van je project. Dit kan er uitzien als volgt

```kotlin
data class MyTestUiState(val description: String = "Wow, this is amazing")
```

Vervolgens gaan we naar de iOS App source set, en maken we een component aan, dit is een klein voorbeeld om knop te maken die de description naar de console print.


```swift 
struct DisplayView: View {
   @StateViewModel var viewModel = MyTestViewModel()
   
   var body: some View {
      let state = viewModel.state.value as! MyTestUiState
      Button(
            print(state.description) // This prints the current state value, which is "Wow, this is amazing"
        }) {
            Text("Test Click!")
      }
   } 
}
```

Als we de state willen modify, kunnen we dat zo op een simpele manier doen.

```swift
Button(
   state.description = "Updated"
   print(state.description) // This prints the update state value, which is "Updated"
 }) {
   Text("Test Click!")
 }
```

## 2.5 Networking

Voor het netwerken gaan we gebruikmaken van [Ktor](https://ktor.io/). Ktor is een framework dat puur opgebouwd is uit kotlin, ook wordt dit ondersteund door zowel iOS als Android. Het is een heel bekend networking framework dat ervoor zorgt dat er meer dan genoeg artikelen, tutorials en documentatie over is. Nog een voordeel van Ktor is dat het heel veel gebruik maakt van coroutines, dit zorgt ervoor dat wij ons daar geen zorgen over moeten maken. Ook kan Ktor voor betere CPU/IO taken performance zorgen, dit komt omdat Kotlin extreem efficiënte concurrency support heeft [Source](https://reflectoring.io/introduction-to-ktor/). 

## 2.6 Databases

Als locale database gaan we [SQLDelight](https://github.com/cashapp/sqldelight) gebruiken. SQLDelight is over het algemeen redelijk bekend, en heeft enorm veel documentatie en tutorials beschikbaar. Ook wordt dit gebruikt in een officiële tutorial van JetBrains zelf. De reden dat we geen realm gebruiken is omdat het een NoSQL database is. Room wordt ook niet gebruikt, maar de reden daarvoor is omdat dat niet ondersteund wordt door iOS. 

De reden waarom SQLDelight zo goed is voor deze opdracht is omdat het typesafe code API's genereert op basis van je SQL statements. Dit is zeer handig voor complexe(re) operaties. SQLDelight is ook zeer efficiënt omdat het in runtime geen queries moet parsen en interpreteren [Source](https://www.baeldung.com/kotlin/sqldelight).

Room VS SQLDelight
[Source 1](https://medium.com/huawei-developers/roomdb-vs-sqlite-exploring-database-options-for-android-development-1120151e6737)
[Source 2](https://stackoverflow.com/questions/65425352/sqldelight-slow-performance-compared-to-room)

Room staat bekend voor heel goede performance optimalisaties door het onderliggend gebruik van SQLite. SQLDelight doet aan compile-time query verificatie, dit zorgt voor het elimineren van runtime errors. Ook wordt LiveData en RxJava ondersteund door room, dit zorgt voor efficiënte data observatie voor de synchronisatie van UI.

De focus van SQLDelight ligt bij het genereren van type-safe API gebaseerd op je SQL queries. Het bied niet dezelfde optimalisaties aan als Room, maar je kan wel instellen dat het zo sneller wordt dan origineel, dat moet je doen op de plaats waar je de SQLDelight AndroidDriver configureert.

Room gebruikt veel annotaties voor basis operaties, dit zorgt ervoor dat je veel boiler plate code niet opnieuw en opnieuw moet schrijven, dit is zeker een groot pluspunt. Bij SQLDelight moet je zelf je queries schrijven, gebaseerd op die queries wordt er automatisch Kotlin code gegenereerd, dus het kan heel herhalend worden als je veel soortgelijke queries hebt. 

In conclusie, Room is zeker aan te raden doordat je heel abstract kan werken, en door de geweldige performance. SQLDelight is aan te raden wanneer je focus ligt op een echte type-safe aanpak en volledige controle over de queries die je schrijft.

### SQLDelight implementatie

SQLDelight gaf in het begin redelijk wat problemen, maar eenmaal als je door hebt hoe het werkt, is het zeer simpel. Wanneer alle dependencies zijn toegevoegd die op de officiële tutorial(s) staan, kan je beginnen met de setup.

In je Gradle file van de **Shared** sourceSet, voeg je dit toe
Dit gaat straks een database met de naam "TestDb" genereren.
```gradle
sqldelight {
    databases {
        create("TestDb") {
            packageName.set("db.queries")
        }
    }
}
```
Het zetten van de packageName is heel belangrijk, want SQLDelight gaat zoeken naar die package om de queries uit te voeren, als dit fout is, komen er geen errors, er gebeurt simpelweg niks.

In je **Shared** folder van het project, ga je naar je **commonMain** sourceSet, en maak je een nieuwe folder genaamd "sqldelight" aan. Het is **HEEL** belangrijk dat je dit NIET in de Kotlin subfolder doet, maar rechtstreeks in de "commonMain", zo hoort het er uit te zien.

<img width="466" alt="image" src="https://github.com/ChargeHub-Stage/Charge-Hub/assets/91054329/98b34f1f-19f9-463c-90b0-da5e27b3a8f2"> <br />       
Vervolgens maak je een .sq file aan met hoe je de tabel wilt noemen, bijvoorbeeld "TestTabel", dan noem je de file
"TestDatabase.sq". Zorg wel dat dit in de juiste packages zit! Voor dit voorbeeld zou de filestructuur er zo uitzien.

```Shared
  src
    commonMain
       kotlin
       sqldelight
          db
             queries
                TestDatabase.sq
```

In die file ga je je queries kunnen schrijven, bijvoorbeeld.
```sql
CREATE TABLE TestTabel (
   id INTEGER PRIMARY KEY AUTOINCREMENT,
   testString TEXT NOT NULL
)

createEntry:
INSERT INTO TestTabel (testString) VALUES (?)

```
SQLDelight zet deze .sq files om naar Kotlin code, dit wordt allemaal autogenerated. Wanneer je dus een instance van je database maakt, kan je simpelweg dit doen in code

```kotlin
class TestDatabase(sqlDriver: SQLDriver) {

    private val database: TestDb(sqlDriver)
    private val query = database.TestTabelQueries

    fun insert(value: String) {
      query.createEntry(value)
    }
}
```


## 2.7 API’s / Tools

Tijdens ons project zullen we een aantal externe API’s/Tools moeten gebruiken, in deze sectie gaan we deze bespreken.

### 2.7.1 Firebase

Voor hosted storage gaan we gebruik maken van [firebase](https://firebase.google.com/), dit is een service van google die van alles aanbied: hosted database, authentication, crashlytics, performance monitoring, application hosting, enzo. Firebase is erg gebruiksvriendelijk, het heeft een grote user-base en veel documentatie. 

#### 2.7.1.1 Firestore

Firestore is een document based database, deze maakt gebruik van collections en documents. Collecties en documents kun je vergelijken met tables en rows in een sql database. In tegenstelling tot meeste databases zijn documents in een collectie loosely coupled, wat wil zeggen dat documents in dezelfde collectie niet dezelfde attributen moeten hebben.

Om te beginnen met firestore in kotlin multiplatform begin je met de een nieuw project aan te maken in de firebase console, vervolgens voeg je android en ios toe aan je app, de files die je krijgt plaats je in de scr folder van androidApp en iosApp folder van iosApp respectievelijke. Verder voeg je de dependency van [gitlive](https://github.com/GitLiveApp/firebase-kotlin-sdk) toe aan de build.gradle file van de shared folder, ```implementation("dev.gitlive:firebase-firestore:$version")```, dit is een wrapper rond de standaard sdks van firebase om ervoor te zorgen dat je firebase in de shared folder kan gebruiken en niet aparte implementaties moet maken voor android en ios.
Dan kunnen we nu beginnen met het gebruiken van firestore, om alles overzichtelijk te houden hebben wij een repository gemaakt voor elke table in ons data model. Als voorbeeld gaan we een collectie maken om data van onze gebruikers op te slaan.

```kotlin
import dev.gitlive.firebase.Firebase
import dev.gitlive.firebase.firestore.firestore

class UserRepository {
    companion object { const val user_collection = "USERS" }
    private val firestore = Firebase.firestore
}
```
Onze gebruikers hebben een email, naam en leeftijd.
```kotlin
@Serializable
data class User {
    val email: String,
    val name: String,
    val age: Int
}
```
Om te beginnen zullen we een gebruiker toevoegen. Dit kan met een auto-generated id of eentje die je zelf meegeeft.
```kotlin
class userRepository {
    // auto-generated id
    suspend fun create(user: User) {
        firestore(user_collection).add(user)
    }

    // custom id
    suspend fun create(user: User, id: String) {
        firestore(user_collection).document(id).set(user)
    }
}
```
Als we dan we 1 of meerdere gebruikers willen opvragen kunnen we het volgende doen.
```kotlin
class UserRepository {
    suspend fun getAll(): List<User> {
        return firestore.collection(user_collection).get().documents.map<DocumentSnapshot, User> { it.data() }
    }

    suspend fun getById(id: String): User {
        return firestore.collection(user_collection).document(id).get().data()
    }
}
```
De .get() functie gaat een QuerySnapshot of DocumentSnapshot geven afhankelijk of het 1 of meerdere documenten zijn. Wanneer we 1 document opvragen kunnen we .data() gebruiken om dit om te zetten naar het document dat we willen, ```@Serializable``` helpt hier. Wanneer we meerdere documenten opvragen gebruiken we .documents om de QuerySnapshot om te zetten naar een List van DocumentSnapshot, en op deze list kunnen we dan een map doen om de DocumentSnapshot om te zetten naar ons data model.

Nu willen we een document updaten, dit kunnen we makkelijk doen door het document met de juiste id te vinden en de .update() functie te gebruiken met een instantie van de class met de juiste waarden.
```kotlin
class UserRepository {
    suspend fun update(user: User, id: String) {
        firestore.collection(user_collection).document(id).update(user)
    }
}
```
Als laatst van de basic crud functies gaan we een gebruiker verwijderen, dit is erg voor de hand liggend.
```kotlin
class UserRepository {
    suspend fun delete(id: String) {
        firestore.collection(user_collection).document(id).delete()
    }
}
```
Met deze basic crud alleen gaan we het natuurlijk niet redden, daarom kun je dus ook specifiekere queries doen, we willen bijvoorbeeld alleen de gebruikers die ouder zijn als 18.
```kotlin
class UserRepository {
    suspend get(age: Int): List<User> {
        firestore.collection(user_collection).where {
            "age" greaterThan age
        }.get().documents.map<DocumentSnapshot, User> { it.data() }
    }
}
```

#### 2.7.1.2 Authentication

Authentication met firebase auth is zeer gemakkelijk. Je begint met Firebase te instantieeren, daarna kun je heel gemakkelijk registreren of inloggen door een email en paswoord mee te geven met de functies. Firebase.auth slaat in local storage op welke gebruiker is ingelogd.
```kotlin
class FirebaseRepository {
    private val auth = Firebase.auth

    suspend fun login(email: String, password: String, onSuccess: suspend () -> Unit) {
        auth.signInWithEmailAndPassword(email, password)
        onSuccess()
    }

    suspend fun register(email: String, password: String, onSuccess: suspend () -> Unit) {
        auth.createUserWithEmailAndPassword(email, password)
        onSuccess()
    }

    fun getCurrentUserUid(): String = auth.currentUser?.uid ?: ""
}
```
Firebase authentication houd alleen het email en paswoord bij, als je meer informatie van een gebruiker wilt opslaan zul je zelf een gebruiker in firestore moeten opslaan. Wanneer je dan een nieuwe gebruiker registreert is het aangeraden om de firebase auth uid van de gebruiker op te vragen en deze te gebruiken als id voor het document van de user, dit maakt het makkelijk om de firestore user te linken aan de firebase auth user.

### 2.7.2 Car Connect

Voor het linken van auto’s, gaan we de [carconnect API](https://www.carconnect.io/) gebruiken. Ook kunnen we met deze api gebruik maken van andere services. 


## 2.8 Sharing Resources
Om het leven wat makkelijker te maken, en de string resources wat overzichtelijker gebruiken we een library genaamd [moko-resources](https://github.com/icerockdev/moko-resources). 

Om te beginnen moet je heel wat toevoegen aan je build.gradle files. Voeg de volgende entries toe in de version catalog.
```toml
[versions]
resourcesGenerator = "0.23.0"
mokoGraphics = "0.9.0"

[libraries]
resources = { module = "dev.icerock.moko:resources", version.ref = "resourcesGenerator" }
graphics = { module = "dev.icerock.moko:graphics", version.ref = "mokoGraphics" }
resources-compose = { module = "dev.icerock.moko:resources-compose", version.ref = "resourcesGenerator" }
resources-generator = { module = "dev.icerock.moko:resources-generator", version.ref = "resourcesGenerator" }
resources-test = { module = "dev.icerock.moko:resources-test", version.ref = "resourcesGenerator" }
```

Vervolgens ga je naar de root build.gradle.kts file en voeg je dit toe.

```gradle
buildscript {
    repositories {
        gradlePluginPortal()
    }

    dependencies {
        classpath(libs.resources.generator)
    }
}


allprojects {
    repositories {
        mavenCentral()
        google() // Dit is heel belangrijk, anders kan gradle je andere dependencies niet vinden
        maven("https://maven.pkg.jetbrains.space/public/p/compose/dev") // Dit is heel belangrijk, anders kan gradle je andere dependencies niet vinden
    }
```

Dat is alles wat we moeten toevoegen in de root gradle file. Als dit gedaan is kan je je project syncen. Vervolgens ga je naar de build.gradle file van je **shared** sourceSet. Daar voeg je dit toe in het "plugins" blok.

```gradle
    id("dev.icerock.mobile.multiplatform-resources")
```

Daarna, voeg je dit toe 
```gradle
listOf(
        iosX64(),
        iosArm64(),
        iosSimulatorArm64()
    ).forEach { iosTarget ->
        iosTarget.binaries.framework {
            baseName = "Shared"
            isStatic = true
            export(libs.resources)
            export(libs.graphics)
        }
    }
```

Dit zou er grotendeels al moeten staan, voeg alleen de "export" lijntjes toe. Wanneer dat gedaan is, scroll je naar onder en ga je naar de commonMain sourceSet dependencies, en daar voeg je dit toe.
```gradle
 api(libs.resources)
 api(libs.resources.compose)
 implementation(libs.resources.test)
```

Tot slot, onderaan in je file, voeg je dit toe. Zorg dat je package overeenkomt met je echte package!
```gradle
multiplatformResources {
    multiplatformResourcesPackage = "com.wisemen.chargehub"
    multiplatformResourcesClassName = "SharedRes"
}
```
Ik had een hele hoop problemen met gradle, en de iOS sourceSet, na heel wat op te zoeken kwam het er op neer dat je dit moest toevoegen aan je androidMain sourceSet, zodat het er zo uitziet.

```gradle
androidMain {
   dependsOn(commonMain.get())
   dependencies {...}  
 }
```

Daaronder voeg je dit nog toe voor iOS, wanneer ik dit niet doe, wordt de iosMain sourceSet een gewone folder en niet meer gezien als sourceSet, en dit lost het op.
```gradle
val iosX64Main by getting
val iosArm64Main by getting
val iosSimulatorArm64Main by getting

val iosMain by creating {
    dependsOn(commonMain.get())
    iosX64Main.dependsOn(this)
    iosArm64Main.dependsOn(this)
    iosSimulatorArm64Main.dependsOn(this)
    dependencies {...}
  }
```
Daarna ga je naar je "shared" sourceSet, en maak je een nieuwe folder aan in je commonMain folder. Doe dit **buiten** het Kotlin folder. Klik op "resources". Vervolgens maak je in die resources folder een folder aan "MR/base" dit maakt een geneste folder in MR. Daar maak je een strings.xml file aan met het volgende content.
<img width="439" alt="image" src="https://github.com/ChargeHub-Stage/Charge-Hub/assets/91054329/cdc28236-8832-47f5-abfa-1d821ef79481">


```xml
<?xml version="1.0" encoding="UTF-8" ?>

<resources>
    <string name="hello_world">Hello World</string>
    <string name="hello_x">Hello %s</string>
</resources>
```


Vervolgens ga je naar de "kotlin" folder in je "shared" sourceSet, en daar maak je een expect class Strings aan, dat ziet er zo uit.
```kotlin
 expect class Strings {
    fun get(id: StringResource, args: List<Any>) : String
}
```
Rechterklik op Strings, en voeg de implementatie toe voor iosMain en androidMain.  
Voor de iOS implementatie ziet het er zo uit

```kotlin
actual class Strings {
    actual fun get(
        id: StringResource,
        args: List<Any>
    ): String {
        return if (args.isEmpty()) {
            StringDesc.Resource(id).localized()
        } else {
            id.format(*args.toTypedArray()).localized()
        }
    }
}
```

en voor android ziet het er zo uit
```kotlin
actual class Strings(private val context: Context) {

    actual fun get(
        id: StringResource,
        args: List<Any>
    ): String {
       return if (args.isEmpty()) {
           StringDesc.Resource(id).toString(context = context)
       } else  {
           id.format(*args.toTypedArray()).toString(context)
       }
    }
}

```

Vervolgens moeten we het nog registeren in Koin zodat we dit kunnen injecten, dit doe je zo voor iOS
```kotlin
 single { Strings() }
```
en zo voor android.
```kotlin
 single { Strings(get()) }
```

Om het in android te gebruiken doen we dit.
```kotlin
@Composable
fun SharedStrings() {
  val strings: Strings by inject(Strings::class.java)
  Text(text =  strings.get(SharedRes.strings.hello_world))
}
```

Voor swift doen we het zo.

Eerst maken we in de **shared** commonMain een "Helper" class aan, bijvoorbeeld
```kotlin
class StringsHelper : KoinComponent {
    private val strings: ResourceStrings by inject()

    fun getResourceStrings(): ResourceStrings = strings
}
```
Vervolgens in Swift doen we dit.
```swift
let strings = StringsHelper().getResourceStrings()
Text(strings.get(id: SharedRes.strings().hello_world, args: []))

```

## 2.9 Actual/Expect classes en functions
[Source 1](https://kotlinlang.org/docs/multiplatform-expect-actual.html#rules-for-expected-and-actual-declarations)

In de common source set in de Shared folder,  kan je functions, classes, interfaces, enumerations, or annotations maken. Als je die markeert als "expect",  dan wordt dat de "expected declaration of your construct". Je "expect" constructs mogen geen implementatie hebben. Vervolgens wordt er dan voor elk platform een implementatie verwacht van de "expected declaration". Indien je dat niet doet, dan krijg je compile-time errors. In de andere source sets maak je dezelfde declaratie aan, maar in de plaats van het te markeren als "expect", markeer je het als een "actual", dit is de "actual implementation". Hier ga je dan de platform specifieke code en logica schrijven voor deze declaratie.

Tijdens de compilatie van een specifiek target (iOS of Android bijvoorbeeld), probeert de compiler voor elke "expect" een "actual" te zoeken. Daarom is het belangrijk dat ook de package name overeen komt met waar de "expect" class zich bevind.
 
## 2.10 Hoe werken swift libraries met Kotlin.
Als we in de iosMain zitten in de Shared folder, dan hebben we toegang tot Swift classes, hoe werkt dit? Dit komt allemaal door de swift annotatie **_ @objc_**, die zorgt ervoor dat classes, structures, protocollen, enumeraties, enzovoorts worden blootgesteld aan Objective-C.

Omdat Kotlin en Native beide werken met Objective-C, wilt dit zeggen dat die classes dus gebruikt kunnen worden vanuit Kotlin. De swift compiler, namelijk swift compiled te files in de iOS folder. Dan maakt de Kotlin laag een extra laag aan bindings, die laag zorgt ervoor dat Kotlin met swift communiceren.

Het komt er dus op neer dat alles dat de @objc annotatie heeft gecompileerd wordt naar Objective-C, en dat wordt dan terug gecompileerd naar Kotlin in de iosMain folder. 

## 2.11 SKIE
[SKIE](https://skie.touchlab.co)
In ons project wordt SKIE niet gebruikt, aangezien we redelijk laat pas hierachter kwamen. SKIE zorgt ervoor dat coroutines op de beste manier gebruikt worden binnen swift.

SKIE is heel handig, tijdbesparend zou ik het niet noemen, maar het kan zeker wat hoofdpijn voorkomen als je kijkt naar de features.

Features

### 2.11.1 Direct Linking
Alle code die gegenereerd is, wordt direct aan Xcode gelinkt, daardoor hoef je zelf geen extra deployments meer op te zetten.

### 2.11.2 Flows
Flows kunnen nu gebruikt worden als AsyncSequence in Swift. Dit zorgt ervoor dat het element-type veilig en intact blijft.

### 2.11.3 Suspend Interop
suspend functies in Kotlin kunnen gebruikt worden in Swift op dezelfde manier dat swift "async" functies gebruikt worden. Hieronder valt ook achtergrond threads en cancellation.

### 2.11.4 Transparant Enums
Kotlin Enums worden nu fatsoenlijk omgezet naar swift Enums.

### 2.11.5 Sealed Hierarchies
Sealed classes/Interfaces in kotlin kunnen exhaustively in een "switch" statement gebruikt worden in Swift.

### 2.11.6 Default Arguments
Default arguments in swift worden ondersteund 🎉. 

Bij de installatie/migration naar SKIE kan je in de gradle file per feature kiezen of je het wilt of niet. Heel customisable dus.

## 2.12 Android Supporting KMP
[Blog](https://android-developers.googleblog.com/2024/05/android-support-for-kotlin-multiplatform-to-share-business-logic-across-mobile-web-server-desktop.html)

Android is volop bezig met ondersteuning te verzorgen voor multiplatform, zodat je gemakkelijk business logica kan delen met andere platformen, het idee is om ervoor te zorgen dat dat gedeeld gaat kunnen worden met servers, android devices, iOS devices, desktop apps en webapps. De Android Engineers en JetBrains werken samen om Jetpack libraries te supporten voor KMP. In deze blog wordt er vermeld dat Annotaties, Collections, en DataStore nu volledig ondersteund worden in KMP. 

Ook gaat er support komen voor de validatie van binary compatibility voor iOS. Er is ook verder gewerkt voor support van Lifecycles, Room, en ViewModels. 

De Android Engineers hebben ook samengewerkt met de JetBrains Engineers om de compiler performance te verbeteren. Dit is gelukt met een 18% versnelling tijdens het compilen. Het Android team heeft de build-time ook 2x zo snel kunnen maken. 

# 3 Timeline

In deze sectie gaan we bespreken in welke volgorde we gaan werken, en hoelang we inschatten dat we er mee bezig zijn.  
## 3.1 Project Setup (1 week)

Het allereerste wat we gaan doen is het aanmaken en klaarzetten van ons project zodat we kunnen beginnen met programmeren. Onder de project setup valt het gedeelte van Firebase opzetten, SQLDelight, Ktor, en tot slot ook Koin. We verwachten hier ongeveer een week mee bezig te zijn, omdat het redelijk wat dingen zijn die we klaar moeten zetten.

## 3.2 Componenten (1 dag)

Om te beginnen gaan we alle componenten die in [figma](https://www.figma.com/file/aMaLSUfXzMWsFAR8Lg2OYV/Charge-Hub---Designs?type=design&node-id=331-4944&mode=design&t=CvTCnLeDD1mjZEKN-0) staan implementeren, dit zorgt ervoor dat we alles al ter beschikking hebben, en dat we niet “on the go” componenten moeten bijmaken. Hier verwachten we ongeveer een dag mee bezig te zijn.

## 3.3 Onboarding (1.5 weken)

Wanneer we onze componenten eenmaal af hebben, kunnen we naar het onboarding gedeelte gaan. Dit bestaat uit meerdere onderdelen, namelijk het inloggen/registreren, profiel vervolledigen, en permissies.  
  
### 3.3.1 Inloggen/Registreren (2-3 dagen)

Dit is het eerste onderdeel van de onboarding waar we mee beginnen. We verwachten hier ongeveer een 2-3 tal dagen mee bezig te zijn. Dit is inclusief form validatie. Dit doen we met behulp van Firebase. 

### 3.3.2 Profiel Vervolledigen (1 week)

Wanneer het inloggen en registratie gedeelte af is, zullen we naar het profiel vervolledigen gaan. Dit houdt in het registreren/linken van je voertuig. Aangezien we hiervoor de externe carconnect API gaan gebruiken, die we nog nooit gebruikt hebben, verwachten we dat we ongeveer een week hiermee bezig gaan zijn. 

### 3.3.3 Permissies ( < 1 dag)

Als laatste bij de onboarding gaan we het permissies vragen regelen, dit is nodig zodat de app meldingen kan sturen naar de gebruiker. We verwachten hier minder dan een dag mee bezig te zijn.

## 3.4 Quick Reservatie (2 weken)

Dit is het deel waarbij gebruikers een reservatie kunnen maken. Op deze pagina staan de beschikbare tijdsloten voor reservaties, met ook informatie over je eerstvolgende reservatie. Ook ga je in dit deel je reservaties kunnen bewerken. We zullen er rekening mee moeten houden dat reservaties niet overlappend kunnen zijn, zodat een laadpaal niet dubbel geboekt kan worden. Dit is 1 van de grotere onderdelen van de applicatie, hier schatten we een 2-tal weken mee bezig te zijn.

  
## 3.5 Custom Reservatie (2-3 weken)

Bij de custom reservaties kunnen gebruikers hun eigen tijdsloten maken, dit gaat wat langer en wat lastiger zijn aangezien we ons eigen kalender systeem moeten gaan schrijven. Daarom denken we dat dit ongeveer 2 tot 3 weken zal duren.

## 3.6 Verloop Laadbeurt (2 weken)

Nadat het reserveren is afgerond zullen we beginnen aan het verloop van de laadbeurt, hier kan de gebruiker informatie zien over de huidige laadbeurt. Hiervoor gaan we uitzoeken hoe we een timer runnen, die zowel live update, maar ook onthouden wordt wanneer de applicatie afgesloten wordt, hier schatten we ook ongeveer 2 weken voor in.

## 3.7 Mijn Reservaties (2-3 dagen)

Tot slot gaan we voor het MVP een pagina maken waar al je eigen reservaties op gezien kunnen worden. Hier verwachten we 2 tot 3 dagen mee bezig te zijn. Je zult de begin/eind tijden van je reservaties kunnen zien, maar ook aan welke paal je gereserveerd hebt. 

## 3.8 Extra’s

Wanneer we klaar zijn met het MVP, kunnen we beginnen aan de extra dingen voor de applicatie. 

### 3.8.1 Leveling Systeem

De eerste extra waar we aan beginnen is het leveling systeem, wanneer je goed gedrag vertoont, dat je punten bij krijgt, en als je slecht gedrag vertoont, zal je punten verliezen. 
### 3.8.2 Instellingen

Vervolgens beginnen we aan de instellingen.

# 4 Data Model
In dit onderdeel gaan we het datamodel uitleggen.

## 4.1 Entiteiten

### 4.1.1 User
Voor de users gaan we het email, wachtwoord, naam, level, en huidige punten aantal bijhouden. Vervolgens voor onze level entity gaan we een level bijhouden.

### 4.1.2 Level
Voor een level gaan we de waarde van het level zelf opslaan, maar ook de "requiredPoints" en de "pointsToNextLevel", de requiredPoints zijn de punten die nodig zijn om het huidige level te behalen. De pointsToNextLevel zijn het aantal punten dat je moet behalen om naar het volgende level te gaan.

### 4.1.3 Car
Voor een auto houden we bij tot welke user hij behoort. Ook slaan we het merk en de nummerplaat op.

### 4.1.4 Reservation
Voor een reservatie houden we bij van welke user hij is, dit is Null Allowed. De reden hierachter is zodat we gemakkelijk kunnen kijken of een reservatie beschikbaar is door een simpele null-check te doen. Dan moeten we niet een extra variable in de tabel steken. Voor de reservaties houden we ook bij aan welke laadpaal hij zit, en uiteraard de start en eind tijd.

### 4.1.5 ChargeHub
Voor een laadpaal houden we alleen de naam bij.

## 4.2 Relaties
In dit onderdeel gaan we elke relatie tussen de tabellen uitleggen.

### 4.2.1 R1
Dit is de relatie tussen een User en een Car, een car kan maximaal tot 1 User behoren, terwijl een User meerdere auto's kan hebben.

### 4.2.2 R2
Dit is de relatie tussen een User en een Reservation, een User kan meerdere reservaties hebben, terwijl een reservatie maar tot 1 persoon kan behoren.

### 4.2.3 R3
Dit is de relatie tussen een Reservation en een ChargeHub, een Reservation kan maar tot 1 ChargeHub behoren, terwijl een ChargeHub meerdere reservaties kan hebben.

### 4.2.4 R4
Dit is de relatie tussen een User en een Level, een user kan maar 1 level hebben, terwijl een level tot meerdere users kan behoren.


<img width="1102" alt="image" src="https://github.com/ChargeHub-Stage/Charge-Hub/assets/91054329/49c32c41-1fae-4d42-881b-40121a243ca9">
