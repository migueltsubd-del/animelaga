# Anime Legends Mod (Minecraft Java 1.21.1 - NeoForge + GeckoLib)

Proyecto estructurado desde cero para subir directamente a **GitHub** y compilar el archivo **`.jar`** mediante **GitHub Actions** (`./gradlew build`).

## 13 Personajes Icónicos Incluidos
1. **Mikasa Ackerman** (*Attack on Titan*) — Cuerpo a Cuerpo / Velocidad
2. **Rem** (*Re:Zero*) — Cuerpo a Cuerpo / Equilibrado
3. **Zero Two** (*Darling in the Franxx*) — Cuerpo a Cuerpo / Fuerza
4. **Nezuko Kamado** (*Demon Slayer*) — Cuerpo a Cuerpo / Fuerza
5. **Hinata Hyuga** (*Naruto*) — Cuerpo a Cuerpo / Velocidad
6. **Saber Artoria** (*Fate/stay night*) — Cuerpo a Cuerpo / Equilibrado
7. **Makima** (*Chainsaw Man*) — A Distancia / Proyectiles
8. **Marin Kitagawa** (*My Dress-Up Darling*) — Soporte / Curación
9. **Violet Evergarden** (*Violet Evergarden*) — Cuerpo a Cuerpo / Equilibrado
10. **Anya Forger** (*Spy x Family*) — Soporte / Curación
11. **Lucy Heartfilia** (*Fairy Tail*) — A Distancia / Proyectiles
12. **Asuka Langley** (*Neon Genesis Evangelion*) — Cuerpo a Cuerpo / Fuerza
13. **Frieren** (*Frieren: Beyond Journey's End*) — A Distancia / Proyectiles

## Cómo compilar el `.jar` en GitHub
1. Sube todos los archivos de este proyecto a un repositorio en **GitHub** (asegúrate de incluir los archivos del Gradle Wrapper `gradlew`, `gradlew.bat` y `gradle/wrapper/` si los generas localmente con `gradle wrapper`).
2. Ve a la pestaña **Actions** de tu repositorio y ejecuta el workflow **Build Minecraft Mod JAR**.
3. Al terminar, descarga el artefacto **anime-legends-mod-jar** donde estará el archivo `.jar` compilado en `build/libs/`.
