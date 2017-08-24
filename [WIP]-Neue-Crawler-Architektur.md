Im folgenden möchte ich meine Planungen und Vorstellungen bezüglich der angestrebten neuen Crawler Architektur vorstellen.

Die hier beschriebene Architektur ist ein erster wurf und kann sich während der Umsetzung noch ändern wenn mir/uns z.B. noch unstimmigkeiten auffallen.

Der aktuelle Umsetzungsstand kann im MServer Branch [feature/cleanup](https://github.com/mediathekview/MServer/tree/feature/cleanup) + MLib [feature/mserverCleanup](https://github.com/mediathekview/MLib/tree/feature/mserverCleanup) gefunden werden.


Stellen an denen in diesem Dokument noch "//TODO" seht sind noch nicht fertig beschrieben und werden folgen.

***

# Allgemein

Die Hauptintension bei der neuen Architektur ist es die Crawler, mit Hilfe von Vererbung, auf eine möglichst einheitliche Codebasis zusammen zu führen und so Code duplicationen zu vermeiden und Fehlerquellen zu minimieren. 
Außerdem soll die Crawlerlogik komplett von eventuellen UIs entbunden werden um die UIs einfach austauschbar machen zu können und so z.B. neben einer GUI auch eine reine Konsolen UI und eine UI ohne Menü die alle nötigen Infos aus den Konfigs zieht.
Desweiteren ist geplant, die gemeinsame Codebasis auf dem [ForkJoinFramework](https://docs.oracle.com/javase/tutorial/essential/concurrency/forkjoin.html) aufbauen zu lassen. Dieses Framework ist darauf ausgelegt rekursive Arbeiten durchzuführen. Dementsprechend sollen die einzelnen Teilaufgaben der Crawler, wo möglich, rekursiv aufgebaut werden. Nicht rekursiv durchführbare Aufgaben werden entweder gemeinsam mit der nächsten übergeordneten rekursiven Aufgabe durchgeführt oder als Callable gemeinsam mit dem [ExekutorService](http://openbook.rheinwerk-verlag.de/javainsel9/javainsel_14_004.htm) ausgeführt.

Neben dieser angestrebten Ziele / Grundsätze soll ein neues Konfigurationssystem auf Basis von YML Datein so wie ein neues Filmlisten Format eingeführt werden. Diese beiden werde ich im Wiki von MLib genauer beschreiben und anschließend hier entsprechend Verlinken.

# Schnittstelle `CrawlerManager`
//TODO

# Codebasis `AbstractCrawler`
//TODO

# Benachrichtungssystem + Fortschrittsverfolgung mit Listenern
//TODO