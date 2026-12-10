# Exkurs: Bugs durch Nebenläufigkeit

| Anwendung  | Typ          | Non-Deadlock | Deadlock |
| ---------- | ------------ | ------------ | -------- |
| MySQL      | Datenbank    | 14           | 9        |
| Apache     | Web Server   | 13           | 4        |
| Mozilla    | Wen Browser  | 41           | 16       |
| OpenOffice | Office Suite | 6            | 2        |

Basierend auf einer Studie \[1] lassen sie die Fehler zunächst nach **Deadlock und Nicht-Deadlock** Fehlern aufgliedern. 1/3 der Fehler lassen sich dabei auf Deadlocks zurückführen.

Warum ist das interessant? Zu verstehen, wo die Fehler herkommen, ermöglicht es uns bessere und robustere Software zu schreiben. Da gilt übrigens nicht nur für Betriebssysteme!

Noch einige Daten aus der Studie:

* Sucht man nach den nachfolgen genannten beiden Fehlern, findet man den größten Teil der Nicht-Deadlock-Fehler.
* **Die meisten Nebenläufigkeitsfehler entstehen durch 1 oder 2 Threads** (also nicht durch viele Threads)
* **Mehr als 20% der Deadlock-Fehler entstehen in einem einzigen Thread**
* **Die meisten Deadlock-Fehler entstehen durch den Zugriff auf nur 1 oder 2 Ressourcen**

## Atomic Violation und Order Violation

Zwei Fehlerklassen bei Nicht-Deadlocks sind für uns von besonderem Interesse:

* **Atomic Violation** (Zugriff auf eine geschützte Ressource)
* **Order Violation** (Einhaltung einer Reihenfolge)

\
Atomic Violation
----------------

> **Definition Atomic Violation**: The desired serializability among multiple memory accesses is violated (i.e. a code region is intended to be atomic, but the atomicity is not enforced during execution).” \[1]

Beispiel aus MySQL:

Thread 11

{% tabs %}
{% tab title="C" %}
```
if (thd->proc_info) 
{ 
  fputs(thd->proc_info, ...); 
}
```
{% endtab %}

{% tab title="Java" %}
```java
if (thd.procInfo != null)
{
  System.out.print(thd.procInfo);
}
```
{% endtab %}
{% endtabs %}

Thread 2:

{% tabs %}
{% tab title="C" %}
```
thd->proc_info = NULL;
```
{% endtab %}

{% tab title="Java" %}
```java
thd.procInfo = null;
```

{% hint style="info" %}
In Java stürzt das Programm hier nicht mit einem Speicherzugriffsfehler ab. Stattdessen wirft es eine `NullPointerException` oder gibt `null` aus. Die Atomic Violation bleibt trotzdem bestehen. Abhilfe schafft auch hier ein Lock (`synchronized`/`ReentrantLock`) um Prüfung und Zugriff, oder man liest das Feld einmal in eine lokale Variable.
{% endhint %}
{% endtab %}
{% endtabs %}

* Thread 1 prüft auf Nicht-Null, um dann einen Wert zu setzen
* Wird Thread 1 nach der Prüfung (also vor dem Setzen des Wertes unterbrochen) und Thread 2 setzt den Pointer auf Null, dann passiert was?
* Referenz ist auf Null gesetzt und wenn Thread 1 wieder läuft, wird das Programm vermutlich abstürzen…

**Lösung:** Den kritischen Abschnitt durch ein Lock (Mutex, binäre Semaphore) schützen.

## Order Violation

> **Definition: Order Violation:** The desired order between two (groups of) memory accesses is flipped (i.e., A should always be executed before B, but the order is not enforced during execution)” \[1]<br>

Thread 1:

{% tabs %}
{% tab title="C" %}
```
void init() {
  mThread = PR_CreateThread(mMain, ...);
}
```
{% endtab %}

{% tab title="Java" %}
```java
void init() {
  // Thread.ofPlatform().start(...) erzeugt UND startet den Thread –
  // die Zuweisung an mThread erfolgt erst danach
  mThread = Thread.ofPlatform().start(this::mMain);
}
```
{% endtab %}
{% endtabs %}

Thread 2:

{% tabs %}
{% tab title="C" %}
```
void mMain(...) {
  mState = mThread->State;
}
```
{% endtab %}

{% tab title="Java" %}
```java
void mMain() {
  mState = mThread.getState();   // mThread kann hier noch null sein!
}
```

{% hint style="info" %}
Schreibt man in Java `mThread = new Thread(...); mThread.start();`, ist die Zuweisung abgeschlossen, bevor der Thread startet. Der Fehler tritt dann nicht auf. Die Order Violation entsteht erst, wenn Erzeugen und Starten in einem Schritt passieren. Ohne `volatile` oder Synchronisation ist außerdem nicht garantiert, dass der neue Thread die Zuweisung überhaupt sieht.
{% endhint %}
{% endtab %}
{% endtabs %}

Was passiert hier?

* Thread 2 geht davon aus, dass `mThread` bereits initialisiert ist (d.h. != Null)
* Wenn Thread 2 sofort läuft, nachdem er erzeugt wurde, konnte Thread 1 die Referenz aber noch nicht zuweisen
* Ist das klar warum? Thread 1 wurde dann ja direkt vor der Zuweisung unterbrochen…

## **Fazit Nicht-Deadlock-Fehler**

*
  * **97% der nicht auf Deadlocks basierenden Fehler sind die beiden zuvor behandelten Fehlertypen** (Atomic Violation bzw. Order Violation)
  * **Statische Code-Analyse** kann hier helfen die Fehler vorzubeugen
  * Die **Fehler sind oft nicht leicht zu finden**
  * Die **Fehlerbehebung erfordert oft das Refactoring größerer bzw. großer Mengen von Code** oder von Datenstrukturen

## Deadlocks

Wie entsteht eigentlich ein Deadlock?

Thread 1:&#x20;

{% tabs %}
{% tab title="C" %}
```
pthread_mutex_lock(L1); 
pthread_mutex_lock(L2);
```
{% endtab %}

{% tab title="Java" %}
```java
L1.lock();
L2.lock();
```
{% endtab %}
{% endtabs %}

Thread 2:

{% tabs %}
{% tab title="C" %}
```
pthread_mutex_lock(L2); 
pthread_mutex_lock(L1);
```
{% endtab %}

{% tab title="Java" %}
```java
L2.lock();
L1.lock();
```

{% hint style="info" %}
`L1` und `L2` sind hier `ReentrantLock`-Objekte. Mit `synchronized` sieht derselbe Deadlock so aus:

```java
// Thread 1                 // Thread 2
synchronized (L1) {         synchronized (L2) {
  synchronized (L2) {         synchronized (L1) {
    ...                         ...
  }                           }
}                           }
```
{% endhint %}
{% endtab %}
{% endtabs %}

* Thread 1 hält Lock `L1`, wartet auf Lock `L2`, allerdings hält Thread 2 das Lock `L2` und wartet auf `L1`
* Problem: Der Deadlock muss nicht zwangsweise auftreten

<figure><img src="https://raw.githubusercontent.com/aheil/os/main/img/os.09_1.deadlock.png" alt=""><figcaption></figcaption></figure>

Ursachen für Deadlocks

* Komplexität von Programmen – am Beispiel Betriebssysteme und dem Zugriff auf Ressourcen vermutlich intuitiv sichtbar
* **Kapselung**: Versteckt Implementierungsdetails vor dem Aufrufer… aber auch andere Dinge. Beispiel Java Vector Klasse:
* Beispiel: Java Klasse Vector

```
Vector v1, v2;
v1.AddAll(v2); 
```

* Methode muss multi-thread-safe sein um Effekte wie zuvor beschrieben zu vermeiden
* Daher wird ein Lock für beide Variablen (`v1` und `v2`) angefordert
* Ruft ein anderer Thread nun `v2.AddAll(v1)` auf besteht Potential für ein Deadlock

## **Bedingungen für Deadlocks**

Damit ein Deadlock entstehen kann müssen **vier Bedingungen** entstehen:

* **Mutual Exclusion:** Threads fordern exklusiven Zugriff auf eine Ressource an
* **Hold-an-Wait:** Threads halten Ressourcen, die sie einmal erhalten haben (z.B. Locks) wenn Sie auf weitere Ressourcen (z.B. zusätzliche Locks) warten
* **No Preemtion:** Ressourcen können einem Thread nicht (gewaltsam) entzogen werden
* **Circular Wait** Es existiert eine zirkuläre Beziehung zwischen Threads, die eine oder mehrere Ressourcen blockieren, die von anderen Threads in dieser Kette angefordert werden (vgl. Grafik zuvor)

> Anders ausgedrückt: trifft eine der Bedingungen nicht zu, kann kein Deadlock entstehen, das kann helfen, wenn man versucht Deadlocks zu vermeiden. Wir müssen nämlich nur eine er vier Bedingungen auflösen!

##

\[1] “Learning from Mistakes — A Comprehensive Study on Real World Concurrency Bug Characteristics” by Shan Lu, Soyeon Park, Eunsoo Seo, Yuanyuan Zhou. ASPLOS ’08, March 2008, Seattle, Washington
