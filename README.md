# Alex's Caves Recipe & Tag Fix (Minecraft 1.21.1)

Este es un datapack de compatibilidad esencial diseñado específicamente para **Minecraft 1.21.1** bajo **NeoForge**. Su objetivo principal es arreglar las recetas rotas y solucionar la falta de compatibilidad con las etiquetas ('tags') comunes (como Uranio/Uranium, Azufre/Sulfur, etc.) en el mod **Alex's Caves**.

Al corregir estas etiquetas, se garantiza una perfecta interoperabilidad y visualización de crafteos en el inventario con otros mods técnicos y gestores de recetas populares como **JEI**, **REI** y **EMI**.

---

## 🛠️ Qué soluciona este Datapack
* **Corrección de Tags (Forge/NeoForge):** Añade los identificadores estándar a los materiales de Alex's Caves para que otros mods los reconozcan correctamente.
* **Recetas unificadas:** Repara los crafteos que quedaban inutilizados al mezclar elementos de distintas procedencias o mods tecnológicos/culinarios.

---

## 🚀 Instrucciones de Instalación (¡Prestar Atención!)

El método de instalación varía completamente según el entorno donde se ejecute el juego:

### 💻 Opción A: En Local / Cliente (Mundos Singleplayer)
Si estás jugando partidas individuales o configurando un modpack del lado del cliente usando **Open Loader**:
1. Asegúrate de tener instalado el mod **Open Loader** para la versión 1.21.1.
2. Descarga el archivo `.zip` de este repositorio.
3. Coloca el archivo `.zip` (o su contenido descomprimido) en la siguiente ruta de tu instancia:
   `../config/openloader/data/`
4. Al iniciar Minecraft, las recetas corregidas se aplicarán de forma global y automática a todos tus mundos.

### 🖧 Opción B: En Servidor Dedicado (Multiplayer)
⚠️ **¡OJO! En servidores no se utiliza Open Loader.** La instalación en un servidor siempre debe ser manual en la carpeta del mapa:
1. Accede a los archivos de tu servidor dedicado.
2. Dirígete a la carpeta de tu mundo principal (por defecto suele llamarse `world`).
3. Coloca el archivo `.zip` de este datapack directamente dentro de:
   `../world/datapacks/`
4. Si el servidor ya se encuentra encendido, ejecuta el comando `/reload` en la consola para aplicar los cambios de inmediato sin necesidad de reiniciar.

---

## 📌 Requisitos y Compatibilidad
* **Minecraft:** 1.21.1
* **Mod Principal requerido:** [Alex's Caves](https://curseforge.com)
* **Cargador:** NeoForge / Forge
