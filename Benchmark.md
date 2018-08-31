- **Benchmark:**

-Les performances de Java Util Logging sont significativement affectées par l’absence de gestionnaire en mémoire tampon.
-Il n'y a pas de différence majeure entre Log4j et Logback.
-Log4j et Logback affichent tous les deux environ 50% des performances de la paille optimisée pour un cas particulier.

-L'un des facteurs intéressants du format par défaut de Java Util Logging est qu'il inclut des détails sur la classe et la méthode source.on peut utiliser L'API de walker de Java 9 peut améliorer les performances. !!!!

-Cependant,  ni Log4J ni Logback n’avaient intégré l’API walker de la version antérieure à la publication.

-L'appendice asynchrone de Logback n'est pas recommandé pour la journalisation multithread en raison d'un bogue non résolu dans l'implémentation actuelle.

-Le synchrone de Log4j est le plus rapide de tous les frameworks.

-Les composants asynchrones de Log4j (avec ou sans LMAX) ont à peu près le même débit que l'appender synchrone de Logback.


-Java Util Logging ne peut pas être recommandé en fonction des performances. L'absence d'implémentation du gestionnaire en mémoire tampon a un impact significatif sur les performances de journalisation.

-Comparé à Java Util Logging, Logback ou Log4j 2.x effacent les problèmes de performances. L'enregistreur synchrone d'Apache Log4J est environ 25% plus rapide que l'enregistreur synchrone de Logback, ce qui lui confère un léger avantage. 

-l’ API Stack Walking (Java 9) , fournit une API standard et efficace pour la marche par pile (surprise!) Qui permet de filtrer et d’accéder facilement aux informations contenues dans les traces de pile.

Lien Interessant:https://dzone.com/articles/whos-calling-me-an-overview-of-stack-walking-api-i

