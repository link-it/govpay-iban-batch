# Release Notes

## 2.0.1 — 2026-12-09

Release della linea GovPay 3.10. Oltre alla verifica degli IBAN, il batch confronta l'anagrafica degli Enti Creditori di pagoPA con GovPay e aggiorna le cache lette dalla console. Contiene inoltre la notifica via mail dei report, i metadati Spring Batch persistenti, il supporto a SQL Server e diverse correzioni. Chi aggiorna dalla 2.0.0 deve leggere la sezione *Compatibilità*.

### Funzionalità
- Verifica dell'anagrafica degli Enti Creditori (#15): lo step `ecSyncAcquisitionStep` confronta gli EC dell'intermediario su pagoPA con la tabella `domini` (ragione sociale, aux digit, segregation code, CBILL, stazione).
- Cache per la console (#16): il batch aggiorna `pagopa_iban_cache` e `pagopa_ec_cache`, lette dalla console. Due step di pulizia (`cleanupStaleIbanCacheStep`, `cleanupStaleEntiCreditoriStep`) tolgono le righe che pagoPA non restituisce più. Girano solo se l'acquisizione è terminata correttamente, quindi un disservizio di pagoPA non svuota le cache.
- Notifica via mail dei report (#26): la mail parte solo se la verifica è terminata correttamente e c'è almeno un report con dati, e riporta il numero di IBAN per esito, in totale e per intermediario. Configurazione con le property `govpay.report.*` e le variabili `GOVPAY_REPORT_*`.
- Metriche dei batch (serie `govpay_batch_*` su `/actuator/prometheus`) e cluster-id del nodo: senza `govpay.batch.cluster-id` si usa il nome dell'host.
- Transaction ID e Correlation ID in ogni riga di log e nei parametri delle esecuzioni, propagati anche ai thread delle partizioni.
- Livelli di log modificabili a runtime dalla riga `log_level` della tabella `configurazione`.
- `govpay.batch.enabled=false` spegne lo scheduler interno; `/run` e il profilo cron restano disponibili.

### Correzioni
- Stato degli IBAN pagoPA (#28): gli IBAN attivi risultavano non attivi, perché pagoPA restituisce `ATTIVO`/`DISATTIVO` e non `ENABLED`.
- Paginazione delle API di backoffice pagoPA: le pagine sono numerate da 0, e i primi IBAN o EC di ogni intermediario andavano persi. Il default di `govpay.batch.page-size` passa da 1000 a 100, il massimo ammesso da pagoPA.
- Report CSV: un record per riga, codifica UTF-8, intestazione, nessun file vuoto per gli intermediari senza IBAN.
- Un intermediario senza connettore di backoffice EC non fa più fallire il job: viene escluso con un warning.
- Riepilogo di fine job per intermediario di nuovo stampato nel log.
- `DELETE /api/batch/executions/{id}` con un id inesistente risponde 404 invece di 500.
- Tolto il `RunIdIncrementer`: con Spring Batch 6 faceva perdere i parametri ClusterID, TriggerType e CorrelationID.

### Database
- I metadati Spring Batch sono persistenti su database (JobRepository JDBC). Sono quindi effettivi la guardia anti-concorrenza fra nodi, `govpay.batch.stale-threshold-minutes` e gli endpoint di console del batch.
- Schemi Spring Batch presi senza modifiche da `spring-batch-core` (`/opt/sql/spring-batch` nell'immagine) e svecchiamento da govpay-common (`/opt/sql/cleanup/spring-batch-cleanup.sh -d <data>`).
- Isolamento delle transazioni `READ_COMMITTED`, come il core GovPay (#40).
- `spring.jpa.open-in-view=false`.

### Docker
- Supporto a SQL Server (`GOVPAY_DB_TYPE=sqlserver`); su SQL Server le tabelle Spring Batch si creano in minuscolo.
- Runtime JDK 25; il codice resta compilato per Java 21.
- `GOVPAY_IBAN_BATCH_INTERVALLO_CRON` imposta di nuovo l'intervallo del job.
- Inizializzazione dello schema più robusta: nuovi tentativi se il database non è raggiungibile ed errori di SqlTool riportati nel log.
- La password del database non compare più nei log dell'entrypoint.
- Scansione dell'immagine con Trivy e Grype nella pipeline (#24).

### Aggiornamenti dipendenze
- `govpay-bom` **2.0.6**: Spring Boot **4.1.3**, Spring Framework **7.0.11**, Spring Security **7.1.3**, Hibernate **7.4.17**, Logback **1.6.8**.
- `govpay-common` **2.0.5**.

### Build
- SBOM caricato su Dependency-Track.
- Immagine di sviluppo `linkitaly/govpay-iban-batch-dev` pubblicata per le versioni SNAPSHOT.
- Il profilo `war` produce un war deployabile su application server.
- `sql.zip` prodotto dal profilo `dist` di govpay-bom.

### Compatibilità
**Da leggere prima di aggiornare dalla 2.0.0.**
- **Tabelle applicative:** `sql.zip` non contiene più script per le tabelle applicative. Le tabelle `pagopa_iban_cache` e `pagopa_ec_cache` (con le sequence `seq_pagopa_iban_cache` e `seq_pagopa_ec_cache`) sono di govpay-console-api, che le crea con lo script `console-api-schema.sql` (ramo `3.10.x`). Vanno create prima di avviare il batch.
- **Tabella non più usata:** la tabella `IBAN_PAGOPA_TEMP` e la sequence `seq_iban_pagopa_temp` della 2.0.0 non sono più usate e si possono eliminare.
- **Metadati Spring Batch:** servono le tabelle Spring Batch 6, con la sequence `BATCH_JOB_INSTANCE_SEQ`. L'immagine Docker le crea se mancano. Fuori dal container vanno create con `schema-<database>.sql` di `sql.zip`. Le righe crescono a ogni esecuzione e vanno svecchiate periodicamente con `spring-batch-cleanup.sh`.
- **Variabili d'ambiente rinominate:** `SPRING_DATASOURCE_HIKARI_CONNECTION_TIMEOUT` diventa `SPRING_DATASOURCE_HIKARI_CONNECTIONTIMEOUT`. Con il vecchio nome l'avvio fallisce ("The configuration of the pool is sealed once started").
- **Variabili d'ambiente rimosse,** perché non lette da nessuno: `GOVPAY_BATCH_HEADERS_CHUNK_SIZE`, `GOVPAY_BATCH_METADATA_CHUNK_SIZE`, `GOVPAY_BATCH_PAYMENTS_CHUNK_SIZE`, `GOVPAY_BATCH_SKIP_LIMIT`, `GOVPAY_IBAN_LOGDIR`, `LOGGING_DIRECTORYPATH`, `LOGGING_FILE_NAME`, `LOGGING_FILEPREFIX`, oltre alla property `govpay.batch.skip-limit`.
- **Cluster-id:** fuori dal container il default diventa il nome dell'host al posto della costante `GovPay-iban-Batch`, e cambia di conseguenza il `clusterId` negli eventi del GDE. Nel container non cambia nulla.

## 2.0.0 — 2026-07-11

Release maggiore: migrazione a **Spring Boot 4.1 / Spring Framework 7**. Comporta breaking change (Jackson 3, Spring Batch 6, Hibernate 7): vedere la sezione *Compatibilità*.

### Aggiornamenti dipendenze
- `govpay-bom` aggiornato a **2.0.1** (parent BOM).
- `govpay-common` aggiornato a **2.0.0**.
- Stack di runtime: Spring Boot **4.1.0**, Spring Framework **7.0.8**, Spring Batch **6.0.4**, Hibernate **7.4.1**, Jackson **3.1.4**, JUnit **6.0.3** (Java 21).

### Jackson 2 → Jackson 3
- Migrazione al namespace `tools.jackson.*` (le annotazioni restano su `com.fasterxml.jackson.annotation`).
- Gli `ObjectMapper` custom (`WebConfig`, `IbanPagopaApiClientConfig`) sono ora costruiti tramite `JsonMapper.builder()`, dato che in Jackson 3 l'`ObjectMapper` è immutabile.
- Le feature enum/date sono passate a `EnumFeature` / `DateTimeFeature` (`READ/WRITE_ENUMS_USING_TO_STRING`, `WRITE_DATES_WITH_ZONE_ID`, `WRITE_DATES_AS_TIMESTAMPS`).
- Il supporto `java.time` è integrato e auto-registrato: rimossa la dipendenza `jackson-datatype-jsr310`.

### Spring Framework 7
- Sostituito `MappingJackson2HttpMessageConverter` con `JacksonJsonHttpMessageConverter` (converter Jackson 3) in `IbanPagopaApiService`.

### Spring Batch 6
- Aggiornati i package riorganizzati: `core.job.*`, `core.step.*`, `core.job.parameters.*`, `core.listener.*`, `core.partition.Partitioner`, eccezioni in `core.launch.*`, `infrastructure.item.*`, `infrastructure.repeat.*`.
- `JobConcurrencyService` usa solo `JobRepository`; `JobExecutionHelper` e `AbstractBatchController` (govpay-common) usano `JobOperator` / `JobRepository`.
- `JobExecution.getJobId()` → `getJobInstanceId()`; nuovo costruttore `JobExecution(long, JobInstance, JobParameters)`.

### Spring Boot 4
- `@EntityScan` spostato in `org.springframework.boot.persistence.autoconfigure`.
- Il bean `taskExecutor` è stato spostato in `BatchInfraConfig` per evitare un ciclo di creazione bean: in Boot 4 la `entityManagerFactoryBuilder` inietta la mappa di tutti i bean `AsyncTaskExecutor`, forzandone l'istanziazione durante il setup JPA.

### Build
- OpenAPI Generator: attivati `useSpringBoot4` e `useJackson3`; versione del plugin allineata a quella del BOM (`openapi.tool.codegen.version`).
- Hibernate 7: sostituito `hibernate-jpamodelgen` con `org.hibernate.orm:hibernate-processor` (dipendenza e annotation processor path).

### Compatibilità
**Breaking change.** Aggiornamento non drop-in rispetto alla 1.x:
- Richiede un runtime con stack Spring Boot 4 / Jackson 3; eventuali estensioni o integrazioni che dipendono dal namespace `com.fasterxml.jackson.databind`/`core` o dai package Spring Batch 5 vanno adeguate.
- `govpay-common` **2.0.0** (Spring Boot 4) è obbligatorio: le versioni 1.x non sono compatibili.
- Nessuna modifica funzionale al flusso del batch né allo schema del database.

## 1.0.2 — 2026-05-12

Release di manutenzione: pulizia configurazione logging.

### Configurazione
- Rimosse le direttive `logging.level.*` da `application.properties`. La configurazione di logging non è più hard-coded e viene demandata al runtime (variabili d'ambiente, profili dedicati, configurazione esterna).
- Spostati i livelli `DEBUG` per `it.govpay.iban.batch` e `org.springframework.batch` nel nuovo profilo `application-dev.properties`.
- Il livello `root=INFO` è stato rimosso in quanto coincide con il default Spring Boot.

### Compatibilità
**Attenzione**: chi faceva affidamento sui livelli DEBUG implicitamente attivi deve ora abilitare il profilo `dev` (es. `-Dspring.profiles.active=dev`) o impostare i livelli via variabili d'ambiente / configurazione esterna.

## 1.0.1 — 2026-05-05

Prima release di manutenzione: aggiornamento dipendenze GovPay e potenziamento della pipeline di build/release.

### Aggiornamenti dipendenze
- `govpay-bom` aggiornato a **1.1.3** (parent BOM).
- `govpay-common` aggiornato a **1.1.2**.

### Pipeline
- **SBOM CycloneDX**: aggiunto job `sbom` che genera l'SBOM aggregato (formati `json` + `xml`, schema 1.6) tramite `cyclonedx-maven-plugin`. Eseguito su push su `main`/tag o su richiesta esplicita (`vars.FORCE_SBOM_JOB`); disattivabile con `vars.DISABLE_SBOM_JOB`. L'SBOM viene incluso nel ZIP `release-reports` sotto `reports/sbom/`.
- **OSV Scanner**: aggiunto job `osv-scan` (Google OSV Scanner) eseguito su `main`/tag con fallimento bloccante. Il report SARIF è incluso nel ZIP `release-reports` sotto `reports/osv/`.
- **Cache OWASP Dependency-Check**: chiave basata sulla data e flag `NOUPDATE_FLAG` per saltare l'aggiornamento NVD quando la cache è della stessa giornata.
- **Workflow `refresh-owasp-db`**: aggiornamento notturno della cache NVD per ridurre la latenza dei job di build.
- **Reports ZIP unico**: tutti i report (OWASP, JaCoCo, OSV, licenze, SBOM) collezionati in `release-reports-<tag>.zip` allegato alla GitHub Release.
- **Bump action GitHub**: `actions/upload-artifact` e `actions/download-artifact` portati a v7.

### Codice
- `GdeService`: aggiunto metodo `getConfigurazioneComponente` con delega a `GdeUtils`.
- Aggiunti script SQL di svecchiamento delle tabelle Spring Batch (`spring-batch-cleanup.sql`) per tutti i database supportati (PostgreSQL, MySQL, Oracle, SQL Server, HSQLDB).

### Compatibilità
Nessuna breaking change. Aggiornamento drop-in rispetto alla 1.0.0.
