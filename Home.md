- **Les annotations** : sont des décorateurs appliqués aux constructions Java, telles que les classes, les méthodes ou les champs, qui associent les métadonnées à la construction. 
Ces décorateurs sont bénins et n'exécutent aucun code en eux-mêmes, mais peuvent être utilisés par les structures d'exécution ou le compilateur pour effectuer certaines actions.

 La création d'une annotation nécessite deux éléments d'information: (1) une stratégie de rétention et (2) une 
 cible.Une stratégie de rétention spécifie la durée pendant laquelle l'annotation doit être conservée en termes de 
 cycle de vie du programme,La cible d'une annotation spécifie les constructions Java auxquelles une annotation 
 peut être appliquée. Par exemple, certaines annotations peuvent être valides uniquement pour les méthodes, tandis 
 que d'autres peuvent être valides pour les classes et les champs.

- **les intercepteurs** : 
Un intercepteur est un greffon qui permet d’exécuter une méthode autour d’une autre… Plus clairement, il va ‘intercepter’ l’appel à la méthode cible afin d’effectuer des traitement en amont, en aval ou autour de celle-ci. De ce fait il est possible d’effectuer des vérifications avant d’appeler une méthode (pour vérifier les droits de l’appelant ou initialiser un contexte spécifique par exemple), après un appel (pour clôturer une session ou effectuer une transformation sur l’objet retourné), ou bien autour de l’appel. Cette dernière solution est la plus flexible, donnant la possibilité de faire appel ou non à la méthode cible ainsi que de maîtriser totalement le contexte d’appel.

-La plupart des développeurs enregistrent les données pour trois raisons principales -

1. Surveillance - pour voir comment le code se comporte en termes de débit, d’échelle, de sécurité, etc.

2. Débogage - pour accéder à l’état qui a provoqué l’échec du code (variables, traces de pile…). on peut untiliser un outil comme OverOps  qui aide les développeurs à déboguer les serveurs de stockage et de production, et à comprendre pourquoi les codes et les threads se bloquent.

3. Analytics - exploitez les données en direct de l'application pour en tirer des conclusions sur la manière dont elle est utilisée.

Benchmark:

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

