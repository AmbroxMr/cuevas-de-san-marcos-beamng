# Hacer el mapa de tu pueblo

Lo aprendido con Cuevas de San Marcos, por si quieres hacer otra zona de España. No es un programa que lo haga solo: es el orden que funciona y los tropiezos que te puedes ahorrar.

## 1. Elige el tamaño

Empieza por **2 x 2 km**. Es mejor un pueblo pequeño bien hecho que una comarca vacía. Cuevas empezó con el pueblo y luego creció a 4 x 4 y a 5 x 5 km.

Decide pronto qué sitios importan (la plaza, la iglesia, la carretera buena) y dedícales más tiempo que al resto.

## 2. Consigue los datos

| Qué | De dónde | Para qué |
|---|---|---|
| LiDAR | [Centro de Descargas del CNIG](https://centrodedescargas.cnig.es/CentroDescargas/) | Relieve, alturas, tejados, árboles, muros y cables |
| Foto aérea (PNOA) | El mismo sitio | Colores, medidas en planta, caminos |
| Edificios y parcelas | [Catastro, servicios INSPIRE](https://www.catastro.hacienda.gob.es/webinspire/index.html) | La planta de cada casa |
| Calles, sentidos y señales | [OpenStreetMap](https://www.openstreetmap.org/) | La red de carreteras |

- Coge la cobertura LiDAR **más nueva** que haya. Con la vieja tuvimos que rehacer media base.
- Todos llevan licencia: apunta desde el primer día de dónde sale cada cosa. Los datos originales del Catastro no se pueden volver a repartir; lo que haces con ellos, sí.

### De qué fiarse

- **LiDAR:** lo mejor para alturas. No ve los bordillos, ni debajo de los puentes, ni dentro de los túneles. En un pantano mide el agua como estuviera ese día.
- **Catastro:** bueno en planta. A veces cuenta plantas de más o mete una casa en la calle.
- **OpenStreetMap:** la línea de la calle puede ir torcida y algún sentido puede estar mal.
- **Foto aérea:** cuidado con sombras, copas y piscinas si la usas de suelo.

Si dos fuentes no coinciden, mira una tercera antes de tocar nada.

## 3. Saca la base con MapNG

[MapNG](https://mapng.com) ([código](https://github.com/nikkiluzader/mapng)) es gratis y genera un nivel de BeamNG con relieve, carreteras y edificios. Es un arranque muy bueno, pero repásalo: puede inventar balsas, campos o árboles.

A partir de ahí, lo nuestro son guiones de Python que leen el nivel y los datos y lo van cambiando. Si puedes, haz lo mismo: **que el mapa se monte entero con una orden**. Si lo retocas a mano, perderás los cambios la próxima vez.

## 4. Orden de trabajo

1. **Relieve** con el LiDAR.
2. **Calles**: trazado, ancho y altura. Es lo que más se nota al conducir.
3. **Aceras y muros.** Arregla el terreno antes de poner la acera, porque la acera copia sus picos.
4. **Edificios**: planta del Catastro y altura del LiDAR.
5. **Fachadas.**
6. **Árboles y campo.**
7. **Señales, farolas y pintura del suelo.**
8. **Tráfico y carreras**, lo último.

### Fachadas

- Lo mejor son **fotos hechas por ti**, paseando por el pueblo. Evita caras y matrículas, y no hagas fotos dentro de propiedades.
- [Mapillary](https://www.mapillary.com/) tiene fotos de calle con licencia abierta (CC BY-SA). Hay que citar al autor.
- Mira las condiciones antes de usar cualquier otro servicio de fotos de calle: los comerciales suelen prohibir copiar o sacar datos.
- En casas particulares no pongas nombres de personas, ni en los rótulos ni en los archivos.

### Sitios importantes, a medida

1. Mídelo en la foto aérea.
2. Escribe cómo es, separando lo que has visto de lo que supones.
3. Haz el modelo.
4. Quita el edificio genérico que ocupa su sitio, o se verán los dos.
5. Míralo en el juego desde el mismo punto que tu foto.
6. Pasa con el coche.

## 5. Trampas de BeamNG

Vistas en la versión 0.41:

- **Nombres de piezas:** el número final del nombre de un nodo es su nivel de detalle. Un nodo `casa_22110` no se dibuja; `casa_22_d110`, sí. En el registro sale como «Shape with invalid detail levels».
- **Piezas guardadas:** el juego convierte cada `.dae` y guarda el resultado. Si cambias un modelo sin cambiar su fecha dentro del zip, seguirás viendo el viejo. Borra la caché.
- **Texturas:** en PNG, el juego las reimporta con cada zip nuevo. Mejor en DDS.
- **Carreteras pintadas (DecalRoad):** se ve encima la de `renderPriority` más bajo. También se pintan sobre muros y vallas, salvo que lleven `decalType: "None"`.
- **Suelo:** el terreno va a saltos de 8 mm y el coche los nota. Pusimos encima de las calles una malla lisa e invisible.
- **Borde del mapa:** se acaba de verdad y el coche se cae. Cierra las carreteras antes.
- **Tráfico:** la IA no sabe dar marcha atrás para ceder el paso. En calles estrechas de doble sentido se atasca, así que es mejor que no entre.

## 6. Compruébalo

- **Míralo a pie de calle**, no desde el aire. Lo que rompe el realismo es el peor fallo, no la falta de detalle.
- **Vuelve al sitio exacto** de cada fallo antes de darlo por arreglado.
- **Haz un repaso automático:** un guion que recorra todas las calles y busque escalones, muros en medio y objetos flotando. Encontró en minutos lo que no vimos en cientos de capturas.
- **Haz un mapa de colores** con lo que está bien y lo que falta. Ayuda a decidir por dónde seguir.

![Mapa de calidad de la v0.3](img/mapa_de_calidad_v0.3.jpg)

## 7. Publícalo

- Usa siempre el mismo nombre de zip, sin número de versión, para que el nuevo sustituya al viejo.
- Quita los archivos que no se usen y las notas con datos personales.
- Pon los créditos de los datos.
- Si lo quieres en el repositorio oficial, lee antes las [normas de BeamNG](https://beamng.com/game/support/policies/modding-guidelines/).
