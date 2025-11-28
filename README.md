# TP 15 : Supervision & Monitoring d'une application Spring Boot 

## Avec Actuator • Prometheus • Grafana • Logs structurés

##  Objectifs du TP

Ce TP vise à doter une application Spring Boot de capacités de
supervision comparables à un environnement DevOps de production :

-   Collecte d'indicateurs via **Spring Boot Actuator**
-   Exportation des métriques vers **Prometheus**
-   Visualisation dynamique dans **Grafana**
-   Mise en place d'une **journalisation structurée** (logs JSON,
    niveaux configurés)

##  Étapes Réalisées
##  Mise en place d'Actuator
-   Activation des endpoints Actuator dans `application.properties`
-   Exposition des métriques :
    -   JVM (Heap, Non-Heap, GC...)
    -   Requêtes HTTP
    -   Uptime
    -   Custom metrics (ex : `custom_requests_count_total`)
-   Vérification via :
    `http://localhost:8080/actuator`
    `http://localhost:8080/actuator/prometheus`

### Vérification depuis l'UI Prometheus

-   `custom_requests_count_total`
  <img width="1223" height="668" alt="tp15jee12" src="https://github.com/user-attachments/assets/c78ceaeb-8ad2-408c-b105-7a988017e421" />

-   `rate(custom_requests_count_total[1m])`

  <img width="1184" height="599" alt="jee15dfkef" src="https://github.com/user-attachments/assets/3b134e18-c448-4d8f-8b69-46debcb98027" />

-   `http_server_requests_seconds_count`
  <img width="1755" height="510" alt="tp15jee11" src="https://github.com/user-attachments/assets/3424be79-d553-4e4c-b1f4-cf40e7f6e011" />

-   `jvm_memory_used_bytes`
  <img width="1056" height="642" alt="tp15jee1" src="https://github.com/user-attachments/assets/ca9d2834-6b71-4025-a485-5316372ce6e1" />


## Visualisation des métriques dans Grafana


<img width="1526" height="718" alt="tp15jeecwcd" src="https://github.com/user-attachments/assets/d9445252-5848-4f89-b376-401a6e3d3bd0" />


<img width="1426" height="680" alt="jee15tppxs" src="https://github.com/user-attachments/assets/a56b1c1a-2b93-48d6-80c6-deb760a8f1e7" />




