# 08. Registre de decisions

Aquest document recull les decisions inicials i de disseny del projecte (UT1 i UT2), les qüestions pendents i els criteris que s'hauran de seguir per mantenir coherent el desenvolupament d'IndieHub.

## 1. Decisions preses

### D01. Nom del projecte
**Decisió:** el projecte s'anomena IndieHub.

### D02. Tipus de producte
**Decisió:** serà una plataforma web orientada a la publicació, la descoberta, la descàrrega i l'execució web de videojocs independents.

### D03. Perfils principals
**Decisió:** els perfils principals són desenvolupadors independents i jugadors. Un mateix usuari podrà fer servir la plataforma amb totes dues finalitats. No caldrà iniciar sessió per consultar el catàleg ni per accedir als jocs.

### D04. Abast de l'MVP
**Decisió:** les sis funcionalitats inicials s'agrupen en tres funcionalitats principals:
- F1. Gestió d'usuaris i publicació de videojocs (O1).
- F2. Consulta i descoberta del catàleg (O2).
- F3. Accés i distribució de videojocs (O3 i O4).

### D05. Descàrrega de videojocs
**Decisió:** la descàrrega dels fitxers dels videojocs forma part del nucli de l'MVP.

### D06. Execució al navegador (condicionada)
**Decisió:** l'execució de builds web compatibles amb WebGL forma part de l'MVP, **condicionada** al resultat satisfactori de la prova inicial de viabilitat tècnica. Si falla o falta temps, passarà a millora futura (reduint la planificació de 88 h a 74 h). No es generarà automàticament una versió web a partir d'un build d'escriptori.

### D07. Valoracions i comentaris
**Decisió:** les valoracions i els comentaris no formen part de l'MVP. Es consideraran per a una versió futura.

### D08. Abast realista
**Decisió:** es prioritzaran els fluxos essencials abans d'afegir funcionalitats avançades de comunitat, distribució o gestió de descàrregues.

### D09. Stack tecnològic (client, servidor i base de dades)
**Decisió:**
- **Frontend (client):** React (resol la qüestió P01).
- **Backend (servidor):** Java amb Spring Boot (resol la qüestió P02).
- **Base de dades:** MySQL per a comptes d'usuari, metadades dels videojocs i referències als fitxers (resol la qüestió P03).

### D10. Emmagatzematge de fitxers (MinIO)
**Decisió:** s'utilitzarà **MinIO** (emmagatzematge d'objectes compatible amb S3) per guardar els arxius `.zip`, imatges i builds WebGL de forma independent a la base de dades (resol la qüestió P04). Cloudflare R2 queda documentat només com a alternativa de contingència en cas que MinIO no resulti viable en desplegament.

### D11. Format d'entrada i validació de builds web
**Decisió:** els videojocs es publicaran en fitxers **`.zip`**. Per a les builds WebGL, el `.zip` haurà d'incloure un fitxer `index.html` a l'arrel com a criteri de validació propi d'IndieHub (resol parcialment P05).

### D12. Gestió de compressió en builds WebGL
**Decisió:** el servidor haurà d'enviar la capçalera HTTP `Content-Encoding` adequada quan els fitxers WebGL estiguin comprimits (gzip o Brotli). Addicionalment, es recomanarà als desenvolupadors exportar sense compressió o amb l'opció *Decompression Fallback* de Unity (`.unityweb`), sense prometre compatibilitat universal amb tots els formats.

## 2. Decisions tècniques i comprovacions pendents

| ID | Qüestió | Motiu | Criteri per decidir / Comprovació pendent |
|---|---|---|---|
| P05 (parcial) | Validació detallada de formats i tipus MIME | Cal assegurar la integritat i seguretat dels fitxers pujats. | Provar la validació amb un `.zip` correcte i un de mal format. |
| P06 | Quina mida màxima i nombre de fitxers tindran les publicacions? | Cal limitar l'ús d'emmagatzematge i ample de banda. | Mesurar mides reals de builds i capacitat disponible (referència itch.io: ~1.000 fitxers, 500 MB extrets, 200 MB/fitxer; no es copiaran directament sense provar). |
| P07 | Com s'aïllaran els builds web al navegador? | Els videojocs publicats poden incloure codi de tercers. | Definir la política de seguretat i aïllament del navegador durant la prova inicial (Fase 6). |
| P08 | Integració Spring Boot + MinIO | Confirmar el funcionament real de l'emmagatzematge. | Completar la prova inicial: crear instància MinIO, pujar un `.zip` des de Spring Boot, desar referència a MySQL i recuperar-lo íntegre. |
| P09 | Prova real de capçaleres WebGL | Garantir que les builds s'executen a Chrome i Firefox. | Provar les tres variants: sense compressió, gzip i *Decompression Fallback*. |
| P10 | Validació de les necessitats N1–N5 | Fins ara s'han definit a partir d'anàlisi de plataformes (itch.io, Steamworks). | Contrastar-les directament amb desenvolupadors i jugadors reals. |

## 3. Supòsits de treball

- La plataforma permetrà publicar videojocs independents.
- Les publicacions inclouran metadades i fitxers associats emmagatzemats a MinIO, amb la seva referència a MySQL.
- La descàrrega i l'execució web són modalitats diferents d'accés.
- L'execució web dependrà de l'existència d'un build compatible i de la viabilitat de la prova inicial.
- Les característiques avançades no es consideraran obligatòries si no s'han aprovat com a part de l'MVP.
- El pressupost i les hores estimades (88 h amb WebGL / 74 h sense WebGL) són orientatius i es revisaran a la UT3.

## 4. Criteri de gestió de canvis

Si l'equip modifica una decisió, haurà d'actualitzar aquest document i els documents de context afectats.

Les decisions s'han de distingir dels supòsits i de les qüestions pendents. Una tecnologia o funcionalitat no es considerarà confirmada fins que l'equip n'hagi acordat explícitament la selecció.

## 5. Historial

| Data | Canvi | Estat |
|---|---|---|
| 2026-10-29 | Definició inicial de l'MVP i registre de decisions (UT1). | Inicial |
| 2026-12-30 | Actualització amb la UT2 del dossier: confirmació de l'stack (React, Spring Boot, MySQL, MinIO), format ZIP amb `index.html`, gestió de compressió WebGL, condicionament de la Fase 6 i noves comprovacions pendents (P08–P10). | Actualitzat |