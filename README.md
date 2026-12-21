<h1 align="center">BLACK DESERT OFFLINE TOOLS &amp; MORE</h1>

<p align="center"><strong>Papu</strong> · Black Desert Online · Windows x64 · Español latino · English · Português do Brasil</p>

## Descargas directas · Direct downloads

**Papu Pesca y Papu Ítems · OFFLINE**  
Abre el mapa de pesca o el recetario directamente en tu PC, incluso si no tienes Black Desert instalado. Puedes consultarlos mientras juegas o con el juego cerrado. No necesitas Steam ni Internet.  
Open the fishing map or crafting guide directly on your PC, even if Black Desert isn’t installed. Use them while you play or when the game is closed. No Steam or Internet connection required.

**Primera apertura** · Extrae el ZIP y abre el único EXE. Cada versión prepara una caché local en `%LOCALAPPDATA%\Papu` para abrir más rápido las siguientes veces. Reserva unos 335 MiB para Ítems y 445 MiB para Pesca, además del archivo descargado. Con la app cerrada, puedes borrar las carpetas `runtime-*` de versiones anteriores dentro de `papu-items` o `papu-pesca`.

**First launch** · Extract the ZIP and open the single EXE. Each version caches its files under `%LOCALAPPDATA%\Papu` for faster launches. Allow about 335 MiB for Items and 445 MiB for Fishing in addition to the download. With the app closed, you can remove old `runtime-*` folders inside `papu-items` or `papu-pesca`.

**Prefijos e Inglés simple · Black Desert SA (Steam)**  
Los instaladores detectan el juego en Steam y necesitan Internet. [¿Juegas sin Steam?](#manual)  
The installers detect the game on Steam and require Internet access. [Playing without Steam?](#manual)

| | Herramienta · Tool | Idioma · Language | Descargar · Download | Código · Source |
|:--:|:--|:--|:--:|:--:|
| <img src="docs/papu-Pesca.png" width="46" alt=""> | **Papu Pesca · OFFLINE**<br>Fishing map · v1.1.1 | ES / EN / PT | **[⬇ ZIP · 270 MiB](https://github.com/chrisdarker/BLACK-DESERT-OFFLINE-TOOLS-AND-MORE/releases/latest/download/Papu-Pesca.zip)** | [Source ZIP](https://github.com/chrisdarker/BLACK-DESERT-OFFLINE-TOOLS-AND-MORE/releases/latest/download/Papu-Pesca-Source.zip) |
| <img src="docs/papu-Items.png" width="46" alt=""> | **Papu Ítems · OFFLINE**<br>Crafting tree · v1.3.0 | ES / EN / PT | **[⬇ ZIP · 151 MiB](https://github.com/chrisdarker/BLACK-DESERT-OFFLINE-TOOLS-AND-MORE/releases/latest/download/Papu-Items.zip)** | [Source ZIP](https://github.com/chrisdarker/BLACK-DESERT-OFFLINE-TOOLS-AND-MORE/releases/latest/download/Papu-Items-Source.zip) |
| <img src="docs/papu-Prefijos-ES.png" width="46" alt=""> | **Prefijos · Español latino** | Español + etiquetas | **[⬇ ZIP · 40 MiB](https://github.com/chrisdarker/BLACK-DESERT-OFFLINE-TOOLS-AND-MORE/releases/latest/download/Papu-Prefijos-ES.zip)** | [Source ZIP](https://github.com/chrisdarker/BLACK-DESERT-OFFLINE-TOOLS-AND-MORE/releases/latest/download/Papu-Prefijos-ES-Source.zip) |
| <img src="docs/papu-Prefijos-EN.png" width="46" alt=""> | **Prefijos · English** | English + tags | **[⬇ ZIP · 40 MiB](https://github.com/chrisdarker/BLACK-DESERT-OFFLINE-TOOLS-AND-MORE/releases/latest/download/Papu-Prefijos-EN.zip)** | [Source ZIP](https://github.com/chrisdarker/BLACK-DESERT-OFFLINE-TOOLS-AND-MORE/releases/latest/download/Papu-Prefijos-EN-Source.zip) |
| <img src="docs/papu-Prefijos-PT.png" width="46" alt=""> | **Prefijos · Português** | Português + etiquetas | **[⬇ ZIP · 40 MiB](https://github.com/chrisdarker/BLACK-DESERT-OFFLINE-TOOLS-AND-MORE/releases/latest/download/Papu-Prefijos-PT.zip)** | [Source ZIP](https://github.com/chrisdarker/BLACK-DESERT-OFFLINE-TOOLS-AND-MORE/releases/latest/download/Papu-Prefijos-PT-Source.zip) |
| <img src="docs/papu-Ingles-Simple.png" width="46" alt=""> | **Inglés simple · Plain English** | Sin prefijos / No tags | **[⬇ ZIP · 40 MiB](https://github.com/chrisdarker/BLACK-DESERT-OFFLINE-TOOLS-AND-MORE/releases/latest/download/Papu-Ingles-Simple.zip)** | [Source ZIP](https://github.com/chrisdarker/BLACK-DESERT-OFFLINE-TOOLS-AND-MORE/releases/latest/download/Papu-Ingles-Simple-Source.zip) |

Extrae el ZIP y abre el archivo de Papu. · Extract the ZIP and open the Papu executable.

[Pesca · Fishing](#fishing) · [Ítems · Crafting](#crafting) · [Prefijos · Prefixes](#prefixes) · [Español / Português → English](#english) · [SHA-256](docs/SHA256SUMS.txt)

### Sobre Papu · About Papu

**ES · Inventario actualizado el 20 de diciembre de 2026**

Hice estas herramientas para mí. Quería tener el mapa de pesca, las recetas y la información de los objetos a mano, todo organizado en mi PC, sin tener que abrir una página web cada vez que juego. Las comparto por si también les sirven.

Trataré de actualizarlas cuando haga falta. Por lo general, dejo fuera los objetos de eventos temporales. Gracias a [BDOLytics](https://bdolytics.com/) y [Garmoth](https://garmoth.com/) por ayudarme a comprobar los datos y completar la información de muchos objetos.

**EN · Item catalog updated December 20, 2026**

I built these tools for myself. I wanted my fishing map, recipes and item info organized and easy to find on my PC without opening a website every time I play. I’m sharing them in case they come in handy for you too.

I’ll try to keep them updated as needed. I usually leave out limited-time event items. Thanks to [BDOLytics](https://bdolytics.com/) and [Garmoth](https://garmoth.com/) for the resources I used to cross-check the data and fill in missing item details.

<a id="fishing"></a>
## Papu Pesca · OFFLINE

**Pesca 1.1.1** · Elige un pez, una zona o un cardumen sin mover el mapa ni cambiar el zoom. Una flecha indica hacia dónde buscar si la referencia queda fuera de vista. Al abrir de nuevo la app, vuelves a tu última posición y escala.

**Fishing 1.1.1** · Select a fish, area or hotspot without changing the map position or zoom. An arrow points toward off-screen locations. Reopening the app restores your last position and zoom.

**Mapa de pesca sin Internet · Offline fishing map**

Busca un pez a la izquierda para ver dónde pescarlo. Selecciona una zona del mapa para consultar las capturas posibles y si necesitas caña o arpón. Los marcadores de cardúmenes indican lugares posibles. Las apariciones y las probabilidades son orientativas.

Search for a fish on the left to highlight its locations. Select a zone to see what you can catch and whether you need a rod or harpoon. Hotspots show possible locations. Spawns and catch rates are estimates.

[![Papu Pesca · Pez Místico y zonas de cardúmenes / Mystical Fish and possible hotspots](docs/pesca.png)](docs/pesca.png)

<a id="crafting"></a>
## Papu Ítems · OFFLINE

**Recetario sin Internet · Offline crafting guide**

Elige una receta y cambia la cantidad para recalcular todo el árbol. Pulsa un ingrediente para consultar sus fuentes, nodos y variantes. Explora cocina, alquimia, procesamiento, talleres y entrega imperial.

Pick a recipe and change the quantity to update the entire tree. Select an ingredient to check sources, nodes and alternatives. Browse cooking, alchemy, processing, workshops and Imperial Delivery.

**Ítems 1.3.0** · Abre **General** para elegir una de las siete categorías. **Todo** queda arriba para buscar en el catálogo completo. Recetas muestra tres objetos por fila y Favoritos muestra cuatro. Al elegir uno, el árbol se abre a la derecha.

**Items 1.3.0** · Open **General** to pick one of seven categories. **All** stays at the top to search the whole catalog. Recipes shows three items per row and Favorites shows four. Select an item to see its crafting tree on the right.

| Recetas · Recipes | Favoritos · Favorites |
| :---: | :---: |
| [![Alquimia · Alchemy](docs/items.png)](docs/items.png) | [![Favoritos · Favorites](docs/favoritos.png)](docs/favoritos.png) |

**Árbol** · Elige ingredientes y cambia cantidades sin volver a dibujar todo el árbol. Al cambiar de receta se centra el resultado y se conserva el zoom. Pulsa el porcentaje para ver el árbol completo. **Todo** cierra los menús y quita los filtros.

**Tree** · Select ingredients and change quantities without redrawing the entire tree. Switching recipes centers the result and keeps your zoom level. Click the percentage to fit the whole tree. **All** closes the menus and clears filters.

**Cómo leer el contador** · Cocina agrupa 321 fórmulas en 154 resultados. Pasa el cursor sobre el contador de Cocina o Alquimia para ver cuántas listas de ingredientes distintas hay.

**Reading the counter** · Cooking groups 321 formulas into 154 results. Hover over the Cooking or Alchemy counter to see how many distinct ingredient lists there are.

**Tesoros y equipo** · En **Especiales → Tesoros** encontrarás las pociones infinitas de Ornette y Odore, las piezas del mapa, la brújula y otros tesoros. En **Equipo especial** elige Blackstar o Soberana y una ranura. Cambia de arma con los iconos al pie del árbol para ver los materiales de cada variante.

**Treasures and equipment** · Open **Specialties → Treasures** for Ornette’s and Odore’s infinite potions, map pieces, compass parts and other treasures. In **Special equipment**, select Blackstar or Sovereign and a weapon slot. Pick a weapon below the tree to see its materials.

**Pecera de Shimcheong** · Para llegar al máximo de 100 espacios, vacía las peceras de Shimcheong y Crio (50 cada una) y combínalas con **L → Fabricar**. Actualizamos la misión y los canjes de guantes de Dahn y zapatos de Ator.

**Shim Cheong’s Fish Tank** · To reach the 100-slot limit, empty both 50-slot tanks (Shim Cheong’s and Crio’s) and combine them with **L → Manufacture**. We also updated the quest and the exchanges for Dahn’s Gloves and Ator’s Shoes.

| Pociones infinitas · Infinite potions | Armas · Weapons |
| :---: | :---: |
| [![Ornette](docs/pociones.png)](docs/pociones.png) | [![Sovereign](docs/armas.png)](docs/armas.png) |


<a id="prefixes"></a>
## Papu Prefijos · Item prefixes · Black Desert SA

La etiqueta al principio del nombre ayuda a distinguir materiales, equipo y objetos de canje. Estas capturas muestran la edición en inglés.  
A short tag before each item name helps you spot materials, gear and exchange items. These screenshots show the English edition.

![Mercado central / Central Market · BLOOD, SEED, DRIED](docs/market.png)

| Español latino | English | Português do Brasil |
|:--|:--|:--|
| `[SANGRE]` Sangre de Waragon | `[BLOOD]` Waragon Blood | `[SANGUE]` Sangue de Waragon |
| `[SEMILLA]` Semilla Marchita | `[SEED]` Dried-Up Seed | `[SEMENTE]` Semente Desidratada |
| `[SECO]` Cangrejo Seco | `[DRIED]` Dried Crab | `[SECO]` Caranguejo Desidratado |

| Canje · Exchange | Comercio · Trade | Equipo · Gear |
|:--:|:--:|:--:|
| [![Blush Leaf](docs/exchange.png)](docs/exchange.png) | [![Shim Cheong's Miraculous Fish Tank](docs/trade.png)](docs/trade.png) | [![Blackstar Vambrace](docs/gear.png)](docs/gear.png) |

<a id="english"></a>
## Español / Português → English · Black Desert SA

**ES** · Si juegas en español o portugués y quieres los textos en inglés, elige [Inglés simple](https://github.com/chrisdarker/BLACK-DESERT-OFFLINE-TOOLS-AND-MORE/releases/latest/download/Papu-Ingles-Simple.zip) para conservar los nombres sin etiquetas o [Prefijos EN](https://github.com/chrisdarker/BLACK-DESERT-OFFLINE-TOOLS-AND-MORE/releases/latest/download/Papu-Prefijos-EN.zip) para ver las categorías. Después selecciona **Español** dentro del juego. Ambas versiones en inglés usan el archivo de español y reemplazan la edición española activa. La edición portuguesa usa su propio archivo.

**EN** · Switching from Spanish or Portuguese to English? Choose [Plain English](https://github.com/chrisdarker/BLACK-DESERT-OFFLINE-TOOLS-AND-MORE/releases/latest/download/Papu-Ingles-Simple.zip) for names without tags or [English with prefixes](https://github.com/chrisdarker/BLACK-DESERT-OFFLINE-TOOLS-AND-MORE/releases/latest/download/Papu-Prefijos-EN.zip) for category labels. Then select **Español** in the game. Both English versions use the Spanish language slot and replace the active Spanish edition. Portuguese uses a separate file.

**PT** · Para jogar em inglês, instale **Inglés simple** ou **Prefijos EN** e selecione **Español** no jogo. Para manter o português com etiquetas, escolha **Prefijos PT**.

<a id="manual"></a>
### Sin Steam · Without Steam

**ES** · Para Prefijos e Inglés simple, actualiza Black Desert SA y cierra el juego y el lanzador. Si Papu te pide la ruta, pega la carpeta que contiene `BlackDesertLauncher.exe` y pulsa **Enter**.

Si ya tienes el archivo `.loc` de Papu para la misma versión de SA, abre la carpeta `ads` dentro de la instalación. Guarda una copia del original fuera del juego y reemplaza solo el archivo del mismo nombre. Los ZIP incluyen el instalador, que genera el archivo de idioma al ejecutarlo.

**EN** · For Prefixes and Plain English, update Black Desert SA and close the game and launcher. If Papu asks for a path, paste the folder containing `BlackDesertLauncher.exe` and press **Enter**.

If you already have a Papu `.loc` file for the same SA version, open the `ads` folder inside your game installation. Back up the original outside the game folder and replace only the file with the same name. Each language ZIP contains an installer that generates the language file when you run it.

| Edición · Edition | Archivo · File | Idioma en el juego · In-game language |
|---|---|---|
| Prefijos ES, Prefijos EN, Inglés simple | `ads\languagedata_es.loc` | Español |
| Prefijos PT | `ads\languagedata_pt.loc` | Português |

### Nota de Chris · A note from Chris

**ES** · Llevo años cambiando los archivos de idioma `.loc` sin tener problemas. Empecé a hacerlo porque encontraba errores gramaticales y nombres de misiones que seguían sin corregirse en la traducción. Esa ha sido mi experiencia personal y no puedo garantizar el mismo resultado para todas las cuentas.

**EN** · I've changed the `.loc` language files for years without any issues. I started doing this because I kept finding grammar mistakes and incorrect quest names in the translation. That's my personal experience, and I can't guarantee the same outcome for every account.

> [!TIP]
> **ES · ¿Por qué necesita Internet el instalador de idioma?**  
> Papu automatiza la descarga que explica la [guía de Reddit de u/Shad0wtrance](https://www.reddit.com/r/blackdesertonline/comments/p8vjss/guide_all_your_bdo_language_file_needs/). Al abrirlo, consulta la versión actual y descarga los archivos `.loc` desde los servidores de Pearl Abyss. Si reemplaza un archivo, guarda una copia de seguridad en `ads`.
>
> Si el mantenimiento semanal restablece el idioma o los prefijos, deja que el juego se actualice, cierra el juego y el lanzador, y vuelve a ejecutar el instalador. Así te ahorras buscar, descargar y renombrar los archivos a mano.
>
> **EN · Why does the language installer need Internet access?**  
> Papu automates the download described in [u/Shad0wtrance’s Reddit guide](https://www.reddit.com/r/blackdesertonline/comments/p8vjss/guide_all_your_bdo_language_file_needs/). When you run it, Papu checks the current version and downloads the `.loc` files from Pearl Abyss servers. If it replaces a file, it saves a backup in `ads`.
>
> If weekly maintenance resets your language or prefixes, let the game update, close the game and launcher, then run the installer again. That saves you the trouble of finding, downloading and renaming the files by hand.

Los ejecutables no tienen firma digital. Puedes comprobar los ZIP con las [huellas SHA-256](docs/SHA256SUMS.txt).  
The executables are unsigned. You can verify each ZIP against the [SHA-256 checksums](docs/SHA256SUMS.txt).

---

Papu es un proyecto independiente de la comunidad. Black Desert pertenece a Pearl Abyss.  
Papu is an independent community project. Black Desert belongs to Pearl Abyss.
