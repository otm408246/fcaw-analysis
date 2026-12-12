# Herramientas, refacciones y tips de quienes ya lo hicieron — clutch (caja fuera) y soportes, Golf Mk6 (5K/PQ35) 1.4 TSI manual 6 vel.

> **Cómo leer estas notas (importante para quien redacte el informe)**
> - **[A]** = página abierta y leída por mí. **[B]** = dato visto solo en el resumen/snippet del buscador porque la página devolvió 403/402 (golfmk6.com, vwvortex.com, myturbodiesel.com, golfmkv.com, Mercado Libre, AutoDoc, Winparts, FCP Euro, ECS Tuning). Los datos [B] son menos fiables: úsense como pista, no como especificación.
> - Los foros en inglés con DIY completos de PQ35 que sí aparecen (golfmk6.com, VWVortex, MyTurboDiesel) son casi todos de **GTI/TDI con caja 02Q** (collarín hidráulico concéntrico, volante bimasa, bridas de 107 mm). **El 1.4 TSI lleva 0AJ o 02S**, que según el manual de taller VW tienen **cilindro esclavo externo + horquilla + collarín mecánico**, bridas de 100 mm y pesan menos. Cada dato dice a qué coche/caja corresponde.
> - No encontré ningún DIY completo, público y legible, específico de Golf Mk6 1.4 TSI con 0AJ/02S. La referencia más cercana y fiable es el manual de taller VW publicado en workshop-manuals.com (capítulos 0AJ y 02S del Golf Mk6).
> - Pares de apriete y secuencia oficial: los cubren otros investigadores; aquí solo aparecen cuando salieron junto a un dato de herramienta/refacción.

---

## 0. Hallazgo previo: qué caja y qué tipo de clutch lleva (condiciona herramientas y refacciones)

### Takeaway
Según las tablas del manual VW para Golf 2009+ (Mk6), el 1.4 de 90 kW (122 hp, CAXA) aparece con **0AJ** (códigos KRG, LHY, MHU) y también con **02S** (código MCB); el 1.4 de 118 kW (160 hp, CAVD/CTHD) aparece con **02S** (código KWB). Ambas cajas usan **esclavo externo y horquilla** (no collarín hidráulico concéntrico) y el capítulo de clutch de la 02S solo documenta "clutch con volante simple", así que mucho de lo que dicen los foros de GTI (CSC, bimasa, bajar subchasis) no aplica tal cual.

### Cited Findings
- 0AJ en Golf 2009+: códigos KRG (07.08–11.08, 1.4 l 90 kW), LHY (11.08–04.11, 1.4 l 90 kW y 1.2 l 77 kW), MHU (08.09–05.10, 1.2 l 77 kW y 1.4 l 90 kW); otros códigos (MHS, LNY, NBW, NBX) solo 1.2 l. Capacidad 2.2 l, brida de flecha Ø 100 mm, relación final 4.056 [A] — [workshop-manuals.com, 0AJ datos técnicos Golf Mk6](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/technical_data/identification_codes_assembly_allocation_ratios_and_capacities/identification_codes_assembly_allocation_ratios_and_capacities_golf_2009_%3F/)
- 02S en Golf 2009+: códigos KWB (1.4 l 118 kW), MCB (1.4 l 90 kW), KVT y MUE (1.8 l 118 kW). Capacidad 2.1 l (caja totalmente desarmada) / 1.9 l (parcial), brida Ø 100 mm, relación final 3.647. (El lector automático advirtió que la asignación de fechas a códigos es ambigua en la página) [A] — [workshop-manuals.com, 02S datos técnicos Golf Mk6](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_02s/technical_data/identification_code_assembly_allocation_ratios_and_capacities/identification_codes_assembly_allocation_gear_ratios_and_capacities_golf_2009%3F/)
- Mecanismo de desembrague 0AJ: collarín (release bearing) + horquilla (release lever) + manguito guía + perno de bola + resorte de retención + **cilindro esclavo** montado con soporte por fuera; el collarín, la horquilla y el manguito guía se sacan y meten juntos; requiere caja fuera [A] — [workshop-manuals.com, 0AJ mecanismo de desembrague](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/clutch_control/clutch_release_mechanism/assembly_overview_clutch_release_mechanism/)
- Mecanismo de desembrague 02S: perno de bola, manguito guía con O-ring vulcanizado, resorte de retención, horquilla, collarín, cilindro esclavo con émbolo (plunger) y un "tornillo de montaje" que sujeta la horquilla mientras se monta la caja [A] — [workshop-manuals.com, 02S mecanismo de desembrague](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_02s/clutch_control/clutch_release_mechanism/assembly_overview_clutch_release_mechanism/)
- En el procedimiento oficial de la 0AJ con motor 1.4 el esclavo se desatornilla, se aparta y se amarra **sin desconectar la tubería**, con la advertencia de no volver a pisar el pedal una vez desmontado [A] — [workshop-manuals.com, 0AJ desmontaje de caja 1.4 l](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/gearbox_mechanicsoperation_constructiondiff./removing_and_installing_gearbox/removing_and_installing_gearbox_golf_2009_%3F_with_1.4l_engine_and_passat_2011_%3F/removing_gearbox/)
- El capítulo de clutch de la 02S en el Golf Mk6 solo contiene "Clutch in connection with simple flywheel" (volante simple) [A] — [workshop-manuals.com, 02S clutch con volante simple](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_02s/clutch_control/clutch/clutch_in_connection_with_simple_flywheel/removing_and_installing_clutch_in_connection_with_simple_flywheel/)
- La vista de conjunto del clutch 0AJ habla solo de "volante" (sin decir si es bimasa), tornillos del plato M6 = 13 Nm o M7 = 20 Nm, y pide elegir disco y plato "según letras de motor" en ETKA [A] — [workshop-manuals.com, 0AJ vista de conjunto clutch](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/clutch_control/clutch/assembly_overview_clutch/)

### Inferences
- Con 0AJ/02S, si no se abre la hidráulica (esclavo apartado con su tubería), **no hace falta purgar el clutch**; la purga solo es necesaria si se cambia el esclavo/bomba o se abre la línea.
- La caja se identifica por las letras grabadas en la carcasa y en la etiqueta de datos del vehículo (maletero/libro de servicio); conviene leerlas antes de pedir nada.

### Gaps
- No pude confirmar con una fuente primaria si el 1.4 TSI manual del Golf Mk6 lleva volante **bimasa** o **monomasa**. El manual VW (02S) apunta a volante simple; catálogos aftermarket listan bimasas LuK para CAXA/CAVD "manual" pero en Tiguan/Q3/Sharan, o para Golf sin distinguir manual/DSG (ver sección 4). **Hay que mirarlo en el coche o por VIN en ETKA.**
- La tabla VW consultada llega a 2010–2011; no vi códigos de caja para un coche fabricado en 2012–2013 ni para CTHD.

---

## 1. Lista de herramientas con medidas exactas (y cuáles especiales son realmente necesarias)

### Takeaway
Las medidas publicadas y verificables son pocas: tornillos grandes de soporte de caja y campana de **18 mm** (reportado en GTI Mk6), tornillo de flecha al cubo con dado de **24 mm de 12 puntas** (M16x1.5x70), puntas **XZN/triple-square** para bridas de flecha (M10 en GTI 02Q; en bridas de 100 mm como las de 0AJ/02S el tornillo catalogado es M8x48), llave de **8 mm** para el purgador, Torx **T25** y Allen **5 mm largo** para la toma/caja de aire. Las herramientas "especiales" imprescindibles en casa se reducen a: **barra soporte de motor**, **gato de transmisión (o adaptador)**, **centrador de disco** y juego XZN; el resto del utillaje VW se puede improvisar.

### Cited Findings
**Utillaje de fábrica (referencia de qué hace falta sustituir/improvisar)**
- Desmontaje de caja 0AJ con motor 1.4 l: soporte de motor **10-222 A** con adaptadores /8 (Golf) y /3, escuadra **T10346** (se atornilla al agujero trasero de la base de batería con tornillo de collar M6x80 o un tornillo de la base), dispositivo de apoyo **3300 A**, soporte de caja **3282** + placa **3282/31** + gancho **3282/49**, aparejo **3336**, torquímetros V.A.G 1331 y 1332, gato de motor/caja **V.A.G 1383 A**, grasa de estrías **G 000 100**, tornillos M6x80 y M6x20 [A] — [workshop-manuals.com, 0AJ herramientas especiales](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/gearbox_mechanicsoperation_constructiondiff./removing_and_installing_gearbox/removing_and_installing_gearbox_golf_2009_%3F_with_1.4l_engine_and_passat_2011_%3F/)
- Clutch (0AJ): contrasoporte de volante **3067**, mandril centrador **3190 A** (o **T10086** en motores con cigüeñal de menor diámetro o con rodamiento de agujas), torquímetro V.A.G 1331, grasa G 000 100 [A] — [workshop-manuals.com, 0AJ desmontar/montar clutch](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/clutch_control/clutch/removing_and_installing_clutch/)
- Ajuste de cables de cambios (0AJ): pasador de bloqueo **T10027 A** [A] — [workshop-manuals.com, 0AJ ajuste del mando](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/gearbox_mechanicsoperation_constructiondiff./selector_mechanism/adjusting_selector_mechanism/)
- Aceite de caja (0AJ): punta **3357** para tapón de llenado de cabeza multidiente; pares 25 Nm (tapón multidiente) / 30 Nm (tapón de hexágono interior). La página no da la medida del hexágono [A] — [workshop-manuals.com, 0AJ llenado de aceite](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/gearbox_mechanicsoperation_constructiondiff./gearbox_oil/filling_with_gear_oil/)
- Retén trasero de cigüeñal (brida de sellado lado caja) en el 1.4 turbo+compresor (familia CAVD/CTHD): útil de montaje **T10134**, inserto de 24 mm V.A.G 1332/11, 3 tornillos M6x35, galgas y vernier; la sección siguiente se llama "extraer brida de sellado con rueda generatriz del cigüeñal" [A] — [workshop-manuals.com, brida de sellado lado caja 1.4 TSI twincharger](https://workshop-manuals.com/volkswagen/golf-mk6/power_unit/4-cylinder_injection_engine_(1.4_l_direct_injection_engine_turbocharger_and_supercharger)/enginecrankshaft_group_pistons/cylinder_block_gearbox_end/removing_and_installing_sealing_flange_on_gearbox_side/)
- Purga: equipo de presión VAS 5234 o V.A.G 1869, manguera de 670 mm V.A.G 1238/B3 [A] — [workshop-manuals.com, 0AJ purga del clutch](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/clutch_control/clutch_operation/bleeding_clutch_system/)

**Medidas reportadas por DIYers / vendedores**
- Golf Mk6 (hilo de golfmk6.com, coche tipo GTI con 02Q): tres tornillos de **18 mm** en el soporte de caja lado conductor (al quitarlos la caja se baja unas 2.5 pulgadas ≈ 6 cm); tornillo superior marcha/caja y otros dos superiores de campana, **3 x 18 mm**; lista de herramientas incluye "XZNs (triple squares)" y "**24mm 12pt** (para el tornillo de la flecha)"; gato de transmisión y barra soporte de motor [B] — [golfmk6.com, DIY Clutch Replacement: Lessons Learned](https://www.golfmk6.com/forums/index.php?threads/diy-clutch-replacement-lessons-learned.223531/)
- Tornillo de flecha al cubo VW WHT005437A: **M16x1.5x70**, "requiere dado de 24 mm de 12 puntas"; se recomienda cambiarlo cada vez que se quita [B] — [FindItParts, Dorman 615-006](https://finditparts.com/products/7947834/dorman-615-006); dado CTA 24 mm 12 pt vendido "para tornillos de flecha y poleas de cigüeñal" [B] — [ECS Tuning, CTA 4995](https://www.ecstuning.com/b-cta-tools-parts/axle-nut-socket-24mmx12pt/cta4995~cta/)
- Bridas de flecha en Mk5 GTI (02Q): "(6) tornillos **triple-square de 10 mm** por lado", amarrando las flechas hacia arriba; ese autor afirma que no hace falta quitar el tornillo del cubo [B] — [VWVortex, So you want to DIY your clutch](https://www.vwvortex.com/threads/so-you-want-to-diy-your-clutch.9041905/)
- Tornillo interior de junta homocinética catalogado como N 911 082 01: **M8x48 triple-square**, 6 por lado (listado para cajas de 5 vel. Mk4 con brida de 100 mm; no confirmado para Mk6) [B] — [IDParts, N91108201](https://www.idparts.com/axle-bolt-inner-oem-all-speed-n91108201-p-1286.html)
- Diámetro de brida: 100 mm en 0A4/0AJ (y 02S según tabla VW), 107 mm en 02Q [A] — [skodabook.ru, especificaciones caja manual Superb B6](https://www.skodabook.ru/en/Superb/B6/transmission/gearbox/specifikacii-ruchnoy-korobki-pereklyucheniya-peredach-i-scepleniya)
- Acceso al purgador en Mk6 (guía ECS para coches de 6 vel. con bloque purgador, tipo 02Q): quitar toma de aire, ducto, MAF y caja de filtro — no hace falta quitar batería; herramientas: **llave de 8 mm** (purgador), **Torx T25** (tornillos de la toma en Mk6; T20 en Mk5), **Allen 5 mm largo** (tornillo de caja de aire Mk6), pinzas para abrazaderas, pico para los seguros de resorte, manguera transparente y botella [A] — [ECS Tuning blog, 6-Speed Clutch Bleeder Block](https://blog.ecstuning.com/6-speed-clutch-bleeder-block-installation/)
- Si se saca la brida de salida de la caja para ganar espacio: tornillo central con **Allen 6 mm** (artículo LuK/PMM sobre un Golf sin especificar generación; puede salir algo de aceite) [A] — [PMM, How to replace a clutch on a VW Golf](https://pmmonline.co.uk/technical/how-to-replace-a-clutch-on-a-volkswagen-golf/)
- Tornillos de rueda: 120 Nm en Golf Mk6 [B] — [workshop-manuals.com, par de tornillos de rueda](https://workshop-manuals.com/volkswagen/golf-mk6/running_gear_axles_steering/wheels_tyres._axle_align/specified_torque_for_wheel_bolts/)
- Advertencia de foro (VR6 Mk3/Mk4, aplicable a todo VAG): las puntas triple-square son obligatorias; usar Allen/Torx en su lugar barre los tornillos [B] — [VWVortex, DIY VR6 transmission removal](https://www.vwvortex.com/threads/diy-vr6-12v-transmission-removal-clutch-and-flywheel-replacement-with-pics.2598360/)
- Mk4 (otra generación, solo como orientación): plato Sachs con 6 tornillos de 12 puntas de 9 mm, plato LuK con tornillos triple-square de 6 mm; volante con triple-square de 12 mm [B] — [JettaJunkie, DIY MkIV clutch](https://www.jettajunkie.com/threads/diy-mkiv-replace-clutch-flywheel-pressure-plate.2076/)

**Especiales: necesarias vs. improvisables**
- Barra soporte de motor: el autor del hilo de golfmk6.com la llama imprescindible ("this is the bomb"); otro forista la compró en Harbor Freight por ~US$59 y añade que hacen falta ganchos para las argollas del motor con capacidad ≥ 1000 lb [B] — [golfmk6.com](https://www.golfmk6.com/forums/index.php?threads/diy-clutch-replacement-lessons-learned.223531/); [VWVortex, MKVI Clutch DIY](https://www.vwvortex.com/threads/mkvi-clutch-diy.6901397/)
- En el Golf el soporte oficial apoya en los largueros superiores "justo antes de la elevación, junto al tornillo", delante del soporte del cofre; se engancha a la argolla izquierda del motor y a la escuadra T10346 atornillada a la base de batería; pide proteger el borde de las salpicaderas con cinta de tela [A] — [workshop-manuals.com, 0AJ desmontaje](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/gearbox_mechanicsoperation_constructiondiff./removing_and_installing_gearbox/removing_and_installing_gearbox_golf_2009_%3F_with_1.4l_engine_and_passat_2011_%3F/removing_gearbox/)
- Alternativa reportada: estabilizar motor y caja con **gatos separados** para poder bajarlos por separado (foro Mk5/Mk6 GTI) [B] — [golfmkv.com, Clutch Replacement: Lessons Learned](https://golfmkv.com/forums/showthread.php?t=161066)
- Los artículos LuK/PMM para Golf dicen "no se requieren herramientas especiales": basta gato de transmisión, soporte/viga de motor y centrador universal; en taller usan elevador de 2 postes [A] — [PMM, How to replace a clutch on a VW Golf](https://pmmonline.co.uk/technical/how-to-replace-a-clutch-on-a-volkswagen-golf/); [PMM, How to fit a clutch on a VW Golf (1.6 FSI BLF)](https://pmmonline.co.uk/technical/how-to-fit-clutch-vw-golf/)
- Bloqueo de volante: el artículo LuK del Golf Mk4 usa una "herramienta de bloqueo de volante"; VW usa el contrasoporte 3067 [A] — [PMM, Golf Mk4](https://pmmonline.co.uk/technical/clutch-replacement-volkswagen-golf/)
- Medidor de bimasa: LuK usa la herramienta **400 0080 10** y publica valores objetivo en repxpert.com; la herramienta Sachs/ZF solo sirve para bimasas ZF [B] — [techtips.ie / LuK, diagnosis of DMF noises](https://www.techtips.ie/LuK/diagnosis-of-dmf-noises.pdf); [ZF Aftermarket, checking the DMF](https://aftermarket.zf.com/en/aftermarket-portal/for-workshops/useful-tips/clutches/checking-the-dmf)

### Inferences
- Lista mínima razonable para comprar/pedir prestado (combinando lo anterior; las medidas no citadas arriba deben confirmarse en el coche): juego de dados y llaves 8–19 mm con **18 mm** en dado normal y largo; dado **24 mm 12 puntas** de impacto (solo si se van a sacar las flechas del cubo); juego **XZN M6–M12** en versión larga (M8 probable para bridas de 100 mm de 0AJ/02S, M10 si fuera 02Q); juego Torx (T25 seguro) y Allen (5 y 6 mm largos); extensiones largas + nudo/wobble para los tornillos superiores de campana; torquímetros (rango bajo ~5–60 Nm y alto hasta ≥ 200 Nm) y goniómetro para aprietes angulares; barra soporte de motor con ganchos; gato de transmisión o adaptador para gato de patín; centrador de disco universal; pinzas para abrazaderas; palancas; alambre/cinchos para colgar flechas y esclavo; jeringa o bomba para aceite de caja.
- En 0AJ/02S (sin CSC, sin SAC documentado) no parecen necesarios ni la herramienta de montaje SAC ni un purgador a presión, salvo que se abra la hidráulica.
- El procedimiento oficial de la 0AJ no saca las flechas del cubo (solo las desatornilla de las bridas y las amarra arriba), así que el dado de 24 mm y las tuercas de rótula pueden no hacer falta; conviene tenerlos por si la flecha izquierda estorba.

### Gaps
- No encontré fuente legible con las medidas de: borne y base de batería, tornillos de la marcha, tuercas de rótula inferior, tornillos del soporte péndulo (dogbone), tornillos de volante y de plato del 1.4 TSI, cabeza de los tornillos de rueda (el encargo asume 17 mm; no lo verifiqué) ni la medida del hexágono/multidiente de los tapones de la 0AJ/02S. Las medidas típicas de PQ35 (10/13/16/18/21 mm) circulan en foros bloqueados; **no las doy por confirmadas**.
- El resumen del hilo de golfmk6.com incluye la frase "los XZN no son lo bastante profundos para este tipo de trabajo" sin contexto; no pude leer a qué tornillo se refiere.
- El DIY más detallado de PQ35 (MyTurboDiesel, Jetta Mk5 TDI 02Q) está tras muro de pago para lectores automáticos (HTTP 402); no extraje su lista de herramientas.

---

## 2. Levantar el coche y sacar la caja: alturas, puntos de apoyo, pesos, método

### Takeaway
Las cajas del 1.4 TSI son ligeras para su clase (**0AJ ≈ 39–39.5 kg, 02S ≈ 44.5 kg**, frente a 55 kg de la 02Q), pero siguen siendo "40–50 kg en posición incómoda". Los puntos de apoyo aceptados en el Mk6 son los refuerzos del estribo (pinch weld) marcados con flechas; no encontré ninguna medición publicada de la altura mínima para sacar la caja por debajo en un PQ35.

### Cited Findings
- Pesos según ficha de servicio Škoda Superb B6 (mismas cajas): 0A4 = 40 kg; **0AJ = 39–39.5 kg**; **02S = 44.5 kg**; 02Q = 55.1 kg (tracción delantera) [A] — [skodabook.ru](https://www.skodabook.ru/en/Superb/B6/transmission/gearbox/specifikacii-ruchnoy-korobki-pereklyucheniya-peredach-i-scepleniya); un catálogo genérico da 45 kg para la familia MQ250 (02R/02S) y 35 kg para MQ200 [B] — [gearboxlist.com MQ250](https://gearboxlist.com/volkswagen/mq250/)
- Puntos de apoyo Mk6 (video 1A Auto para GTI 2010–2014): los pinch welds marcados con flechas son los puntos aprobados y "la parte más fuerte para levantar y soportar"; poner las torres lo más afuera posible del pinch weld; **evitar** subchasis de aluminio, brazos de control, tanque de gasolina, escape, pisos y lámina delgada; revisar que el punto no esté ya aplastado [A] — [1A Auto, How to raise & support 10-14 VW GTI](https://www.1aauto.com/how-to-raise-support-10-14-volkswagen-gti/video/46861)
- Los puntos de fábrica tienden a doblarse si no se usa el gato original o un adaptador que imite su cabeza; se venden adaptadores de pinch weld para torres [B] — [SEATCupra.net, safe jack lift points](https://www.seatcupra.net/forums/threads/safe-jack-lift-points-chassis.472743/latest)
- Método oficial 0AJ + 1.4 l: se quita cubrecárter y la parte baja de la lodera delantera izquierda; se desconecta el escape del motor y su soporte del subchasis; se desatornillan las flechas de las bridas y se amarran lo más arriba posible; se quita el soporte péndulo; se sueltan los tornillos del soporte de caja y **se inclina el conjunto bajándolo con el husillo del soporte**; se empuja el motor hacia delante; la caja se separa de los casquillos guía, se inclina un poco hacia abajo y se baja "librando el subchasis" — **el procedimiento no menciona bajar el subchasis** [A] — [workshop-manuals.com, 0AJ desmontaje](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/gearbox_mechanicsoperation_constructiondiff./removing_and_installing_gearbox/removing_and_installing_gearbox_golf_2009_%3F_with_1.4l_engine_and_passat_2011_%3F/removing_gearbox/)
- En un Golf 1.6 FSI (BLF) el artículo LuK/PMM indica que **no hace falta desconectar el escape**; se quitan ambas ruedas delanteras y la lodera izquierda, la flecha izquierda se suelta de cubo y brida, la derecha solo de la brida [A] — [PMM, How to fit a clutch on a VW Golf](https://pmmonline.co.uk/technical/how-to-fit-clutch-vw-golf/)
- En GTI/02Q hay opiniones encontradas: unos dicen que hay que soportar el motor por arriba y bajar el subchasis; otros que basta con quitar las bridas de salida de la caja; un forista cambió una caja en menos de 4 h con herramienta básica, torres y gato de patín [B] — [VWVortex, MKVI Clutch DIY](https://www.vwvortex.com/threads/mkvi-clutch-diy.6901397/); [go-parts.com, 02Q guide](https://www.go-parts.com/garage/mq350-02q-transmission-volkswagen-golf-gti-2022-2024)
- Golf Mk4 (otra plataforma): el diferencial se atoraba en el subchasis; se resolvió girando la caja 90° en sentido antihorario y bajándola/subiéndola con una eslinga alrededor de la brida [B] — [uk-mkivs.net, DIY changing the clutch](https://uk-mkivs.net/topic/17660-diy-how-to-changing-the-clutch/page-2)
- Regla práctica de foros (otros coches): medir la altura de la campana y dejar esa distancia más unos centímetros entre el piso y los largueros; en Miata bastaron 16.5–18 pulgadas (42–46 cm) bajo el coche [B] — [forum.miata.net](https://forum.miata.net/vb/showthread.php?t=432901)

### Inferences
- Con 40–45 kg, la 0AJ/02S se puede bajar con un gato de patín con adaptador/placa y amarre, pero un gato de transmisión con cuna inclinable reduce mucho el riesgo al reinstalar (hay que alinear la flecha de mando sin colgar la caja del disco).
- Como el manual pide quitar la lodera izquierda y guiar la brida izquierda "pasando el soporte del subchasis", la caja sale por abajo-izquierda; la altura necesaria es la de la caja acostada sobre el gato más el recorrido para deslizarla. Midiendo la campana (antes de bajarla) se puede fijar la altura de las torres; torres de 3 t con ≥ 45 cm de altura útil es un punto de partida prudente (inferencia, no dato medido en PQ35).
- El aviso de "no apoyar en el subchasis de aluminio" viene de un video del GTI; no verifiqué de qué material es el subchasis del 1.4 TSI, así que lo más seguro es apoyar solo en los refuerzos del estribo.

### Gaps
- **Sin dato medido** de altura mínima (cm) para sacar la 0AJ/02S por debajo en Golf Mk5/Mk6.
- Sin fuente sobre capacidad/altura recomendada de torres específica para este trabajo.
- Sin reporte específico de sacar la caja "por el paso de rueda" en PQ35.

---

## 3. Tiempo y si se puede hacer solo

### Takeaway
El tiempo de tarifario para clutch en un Golf de gasolina con caja de este tipo ronda **3.7–4 h** en elevador; para un primerizo en torres las fuentes generales hablan de **6–10 h** y hay reportes de 20+ h en calle. Casi todas las fuentes recomiendan un ayudante al menos para bajar y subir la caja.

### Cited Findings
- "Tiempo de mano de obra recomendado: 3.7 horas" — Golf 1.6 FSI (BLF), kit LuK 622333200, en elevador de 2 postes [A] — [PMM/Schaeffler](https://pmmonline.co.uk/technical/how-to-fit-clutch-vw-golf/)
- "Tiempo de tarifario: 4 horas" — VW Golf (sin especificar), kit LuK 620332200 [A] — [PMM/Schaeffler](https://pmmonline.co.uk/technical/how-to-replace-a-clutch-on-a-volkswagen-golf/)
- Guías generales: taller 3–6 h; aficionado con experiencia 6–10 h en el primer intento [B] — [formulax.in](https://formulax.in/how-long-does-it-take-to-replace-a-clutch-kit-real-time-estimates-by-vehicle-type); [garageboy.com](https://www.garageboy.com/how-to-replace-a-clutch-yourself/)
- Un relato de Audi A1 hecho sin elevador advierte que puede irse fácilmente a 20–22 h [B] — [mercedesmike.com](https://mercedesmike.com/post/audi-a1-clutch-replacement)
- Foros en español insisten en tener una segunda persona para bajar la caja: "50 kilos en posición extraña" [B] — [Club Seat Toledo](https://www.clubseattoledo.com/foro/viewtopic.php?t=5465); [AreaVAG](https://www.areavag.com/foro/archive/index.php/t-47613.html)
- En el hilo de VWVortex del Mk6 un forista dice que la caja es la parte más difícil y que el cambio de clutch en sí "es pan comido" [B] — [VWVortex, MKVI Clutch DIY](https://www.vwvortex.com/threads/mkvi-clutch-diy.6901397/)

### Inferences
- Planear un fin de semana completo (2 días) para un primerizo en torres, con el coche inmovilizado; sumar tiempo si además se cambian los tres soportes y el retén trasero.
- Solo es factible con gato de transmisión y barra soporte, pero el ayudante es muy recomendable en dos momentos: separar/bajar la caja y presentarla al reinstalar.

### Gaps
- No encontré tiempos reportados por dueños de 1.4 TSI con 0AJ/02S ni el tiempo de tarifario oficial VW para este motor.

---

## 4. Refacciones y consumibles (números de parte, contenido de kits, precios)

### Takeaway
Para el 122 hp (CAXA) hay kits de 220 mm de LuK y Sachs listados con collarín mecánico; los precios en Mercado Libre México para "Golf A6 1.4 TSI 2013" rondan **$5,400–$7,000 MXN**. Ojo con dos trampas: muchos volantes bimasa y el "kit" LuK 602 0006 00 que aparecen para CAVD/CTHD son para **DSG de 7 velocidades**, no para manual; y varios números de tornillería que circulan son de Mk4 y no están confirmados para Mk6.

### Cited Findings
**Kits de clutch**
- LuK RepSet Pro **623 3755 21**: listado para Golf VI (5K1) 10.2008–11.2013 1.4 TSI 90 kW CAXA (también Golf Plus, Jetta, Golf VII); la ficha cita la referencia OE 6Q0 721 261 A; precio £225.21 IVA incl.; un comprador con Golf Plus 1.4 TSI reportó que ajustó bien [B] — [Winparts UK](https://www.winparts.co.uk/drivetrain-suspension/clutches/clutch-plate-clutch-kits/c843/clutch-kit-luk-repset-pro-623-3755-21/p1474416.html)
- LuK RepSet **623 3755 00**: anuncio en eBay.de para Audi/Seat/Skoda/VW a EUR 228.25, sin especificaciones [B] — [eBay.de](https://www.ebay.de/itm/395966015655)
- Sachs **3000 950 072**, 220 mm: listado para Golf Mk6 1.4 TSI CAXA 122 hp, caja manual de 6 vel.; incluye collarín Sachs 3189 000 025, plato 3082 002 040 y disco 1878 005 014 [B] — [buycarparts.co.uk, kits Golf VI 1.4 TSI 122](https://www.buycarparts.co.uk/vw/golf-vi-5k1/29992/10151/repair-kit-clutch-complete)
- Valeo **826326**, 220 mm con collarín: aparece en listado del Golf VI Cabrio (517); compatibilidad con el hatchback CAXA no confirmada [B] — [autodoc.parts, Golf 6 Convertible 1.4 TSI](https://www.autodoc.parts/car-parts/repair-kit-clutch-complete-10151/vw/golf/golf-vi-convertible-517/8208-1-4-tsi)
- **No comprar para manual**: LuK **602 0006 00** (+ bimasa 415 0680 09 + tornillos 411 0007 10) se describe como kit de **doble embrague en seco** con accionamiento, ligado a S tronic/DSG; aparece en listados de "Golf VI 1.4 TSI 160 hp" porque ese motor se vendió mucho con DSG7 [B] — [autodoc.co.uk LuK 602 0006 00](https://www.autodoc.co.uk/luk/971765); [eBay](https://www.ebay.com/itm/162333134439)
- México (Mercado Libre, búsqueda de dic. 2026, páginas no abiertas): kit Sachs para Golf A6 1.4 TSI 2013–2014 **$6,345**; kit "Sachs 623371700" Golf 1.4 TSI 2013 **$5,454**; otro Sachs 2013 **$5,486**; LuK de 3 piezas Golf 1.4 TSI 2013 **$5,555**; otras marcas (Safe/PMK) "A6 1.4 TSI 08-13" **$5,876–$7,014** [B] — [Mercado Libre, clutch Golf 2013 TSI](https://listado.mercadolibre.com.mx/clutch-golf-2013-tsi); [Mercado Libre, clutch Golf 1.4 TSI](https://listado.mercadolibre.com.mx/clutch-golf-1.4-tsi)

**Volante**
- LuK **415 0702 10**: bimasa para **caja manual**, 6 barrenos, OE 03C 105 266 H / 03C 105 266 L; letras de motor CAXA, CAVD, CTHD, CAVA, CTHA, BWK, etc., pero la lista de vehículos es Tiguan, Audi Q3 y Sharan (no Golf VI); R 10,130 (rands sudafricanos) [A] — [Modern Auto Parts ZA](https://modernautoparts.co.za/products/dual-mass-flywheel-audi-a1-a3-q3-vw-14-tsi-2008-2016-415070210)
- LuK **415 0506 09**: listado para Golf VI 1.4 TSI 118 kW CAVD/CNWA/CTHD; la ficha no aclara manual vs DSG [B] — [Winparts UK](https://www.winparts.co.uk/drivetrain-suspension/clutches/flywheel/c1678/flywheel-luk-dmf-415-0506-09/p409179.html)
- En Mercado Libre México los "volante bimasa Golf 1.4 TSI" visibles son para **DSG 7** (LuK, $12,995–$13,990 MXN) [B] — [Mercado Libre](https://articulo.mercadolibre.com.mx/MLM-649864347-volante-motor-bimasa-vw-golf-14-tsi-dsg-7-2013-2017-_JM)
- El manual VW del clutch 02S (Golf Mk6) solo documenta volante simple [A] — [workshop-manuals.com](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_02s/clutch_control/clutch/clutch_in_connection_with_simple_flywheel/removing_and_installing_clutch_in_connection_with_simple_flywheel/)

**Mecanismo de desembrague (lo que casi nunca viene en el kit)**
- 0AJ: tornillo del conjunto collarín/horquilla/guía "**siempre sustituir**" (5 Nm + 90°); perno de bola 20 Nm con grasa G 000 100; collarín: "no lavar, solo limpiar con trapo; cambiar si hace ruido"; retén de la flecha de mando en capítulo aparte [A] — [workshop-manuals.com, 0AJ](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/clutch_control/clutch_release_mechanism/assembly_overview_clutch_release_mechanism/)
- 02S: perno de bola 25 Nm con G 000 100; manguito guía con O-ring vulcanizado (si se daña el O-ring se cambia el manguito completo); grasa MoS2 en el punto de contacto horquilla–collarín; tornillo de montaje (o un **M8x35**) para sujetar la horquilla durante el montaje, que se retira después [A] — [workshop-manuals.com, 02S](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_02s/clutch_control/clutch_release_mechanism/assembly_overview_clutch_release_mechanism/)
- Los kits LuK de Golf con horquilla (p. ej. 622333200 para 1.6 FSI) traen clutch, manguito guía, horquilla y collarín; LuK recomienda cambiar siempre collarín y horquilla [A] — [PMM/Schaeffler](https://pmmonline.co.uk/technical/how-to-fit-clutch-vw-golf/)

**Tornillería de un solo uso y soportes**
- Tornillo de flecha al cubo: VW **WHT005437A**, M16x1.5x70, cabeza 12 puntas de 24 mm (equivalente Dorman 615-006) [B] — [FindItParts](https://finditparts.com/products/7947834/dorman-615-006); para Jetta Mk6 1.4T un vendedor lo describe "un solo uso, 200 Nm + 90°" [B] — [ShopDAP, Jetta Mk6 1.4T hardware](https://www.shopdap.com/volkswagen/jetta/mk6_5_2015_2018/1_4t/automatic/fwd/finder-data/steering-suspension/hardware.html)
- Tornillos interiores de homocinética: **N 911 082 01**, M8x48 triple-square, 6 por lado (catalogado para Mk4 5 vel.; Febi N91108201) [B] — [IDParts](https://www.idparts.com/axle-bolt-inner-oem-all-speed-n91108201-p-1286.html)
- Tornillos de soportes motor/caja: **N 105 524 02** (tornillos de estiramiento, juego ECS N10552402KT); anuncios de eBay los listan junto con N 905 969 06 para soporte derecho de motor y soporte izquierdo de caja en Golf Mk5/Mk6, Jetta Mk5, Scirocco, Passat B6/B7 [B] — [ECS Tuning, hardware de soportes](https://www.ecstuning.com/Volkswagen-Golf/Engine/Mount/OE/Hardware/); [eBay, juego tornillos soporte caja](https://www.ebay.com/itm/303075244810); [eBay, juego tornillos soporte motor](https://www.ebay.com/itm/303075244878)
- Soporte péndulo (dogbone): números **1K0 199 855 BB / BF**; juego de tornillos **1K0199855BBKT**; tornillo péndulo–subchasis **N 105 580 02**, M14x1.5x70 [B] — [ECS Tuning, dogbone URO 1K0199855BF](https://www.ecstuning.com/b-uro-parts/dogbone-mount/1k0199855bf~uro/); [ECS Tuning, hardware transmisión Mk6](https://www.ecstuning.com/Volkswagen-MK6/Drivetrain/Mounts/Transmission/Hardware/)
- Los N 105 524 02 son de un solo uso: "pierden fuerza de sujeción si se reutilizan" (guía DIY de motor EA888 en Mk6; da 60 Nm + 90° y 40 Nm + 90°, fuente única y de otro motor) [B] — [custompcguide.net](https://www.custompcguide.net/paul-timing-chain-guide-mk6-ea888/)
- Tornillo de volante VW N 902 061 03 (10x1x19.5, con fijador): ECS lo lista para Golf II–IV, **no** para Mk6 [B] — [ECS Tuning](https://www.ecstuning.com/b-genuine-volkswagen-audi-parts/flywheel-bolt-priced-each/n90206103/)

**Líquidos y grasas**
- Aceite de caja: **0AJ 2.2 l**; **02S 2.1 l** (1.9 l si solo se vació); especificación "según ETKA"; el nivel correcto es al borde inferior del orificio de llenado, se hace girar la caja 2 min con una marcha y se rellena de nuevo [A] — [workshop-manuals.com, 0AJ datos](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/technical_data/identification_codes_assembly_allocation_ratios_and_capacities/identification_codes_assembly_allocation_ratios_and_capacities_golf_2009_%3F/); [0AJ llenado](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/gearbox_mechanicsoperation_constructiondiff./gearbox_oil/filling_with_gear_oil/)
- Catálogos aftermarket dan 75W-80 API GL-4 y ~2.1 l para 02S/0AJ del Jetta 1.4 TSI/1.2 TSI [B] — [cararac.com](https://cararac.com/gear_oil/volkswagen/jetta.html); [autopartspro.co.uk](https://www.autopartspro.co.uk/carparts-online/gear-oil)
- Grasa de estrías del disco: VW **G 000 100** [A] — [workshop-manuals.com, 0AJ clutch](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/clutch_control/clutch/removing_and_installing_clutch/)
- Bomba de clutch (maestro) PQ35: **1K0 721 388 AB** (Sachs, sin interruptor) [B] — [ECS Tuning, hidráulica de clutch Golf](https://www.ecstuning.com/Volkswagen-Golf/Drivetrain/Clutch/Hydraulic/3)

### Inferences
- "Sachs 623371700" en Mercado Libre tiene formato de número **LuK** (623 3717 00), no Sachs: probablemente el anuncio mezcla marca y número; pedir foto de la caja/etiqueta antes de comprar.
- La referencia OE 6Q0 721 261 A citada en la ficha del LuK 623 3755 21 tiene formato de cilindro esclavo VW (grupo 721 261); sugiere que el sufijo "21" del RepSet Pro incluye esclavo externo, pero no lo pude verificar en el catálogo Schaeffler.
- Pedido "de una vez" recomendable: kit de 3 piezas (disco+plato+collarín) según letras de motor; horquilla + manguito guía + perno de bola/resorte si no vienen; tornillo(s) "siempre sustituir" del mecanismo; retén de flecha de mando; tornillos de plato y de volante nuevos si se quita el volante; 12 tornillos interiores de flecha; 2 tornillos de cubo si se sacan flechas; juegos de tornillos de los tres soportes; 2.5 l de aceite de caja; grasa G 000 100 o equivalente de alto punto de fusión sin cobre; líquido de frenos nuevo si se abre la hidráulica.

### Gaps
- Sin verificar en catálogo oficial (Schaeffler REPXPERT, ZF, Valeo, ETKA): contenido exacto, diámetro y nº de estrías de los kits; kit correcto para **160 hp manual (CAVD/CTHD + 02S KWB)** — no hallé ninguno claramente identificado como manual.
- Sin número de parte confirmado para Mk6 1.4 TSI de: tornillos de volante, tornillos de plato, retén trasero de cigüeñal/brida con rueda generatriz, retén y manguito guía de la flecha de mando, tuercas de rótula, bujes de cables de cambios, soporte de motor y soporte de caja (los números 1K0 199 262 / 1K0 199 555 del encargo no aparecieron en ninguna fuente).
- Especificación VW del aceite de caja (número G) y del líquido de frenos: las páginas remiten a ETKA / Rep. gr. 47; no las vi.
- Sin precios de AutoZone México ni de refaccionarias; sin precios mexicanos de collarín, horquilla, soportes o tornillería. Precios USD de FCP Euro/ECS no legibles (403).

---

## 5. "Ya que estás ahí": qué revisar o cambiar

### Takeaway
Las fuentes de fabricantes (LuK/Schaeffler, Valeo, ZF) coinciden en: cambiar siempre collarín y horquilla, limpiar la campana y corregir cualquier fuga de aceite antes de cerrar, revisar volante por sobrecalentamiento, casquillos guía (dowels) y flecha de mando. En el 1.4 TSI el retén trasero es una brida completa que exige el útil T10134, así que solo conviene tocarlo si hay fuga.

### Cited Findings
- Inspeccionar el volante por estrés térmico/desgaste; si se rectifica, quitar lo mismo de la superficie de atornillado; limpiar campana y **reparar fugas de aceite antes de montar**; cambiar collarín y horquilla y limpiar puntos de pivote; revisar limpieza y desgaste de la flecha de mando; revisar casquillos guía y cambiar los dañados; al final revisar y rellenar el aceite de caja [A] — [PMM/Schaeffler](https://pmmonline.co.uk/technical/how-to-replace-a-clutch-on-a-volkswagen-golf/)
- Caso real Golf 1.6 FSI: el ruido al pisar a fondo venía de la horquilla desgastada contra los dedos del diafragma y del collarín gastado [A] — [PMM/Schaeffler](https://pmmonline.co.uk/technical/how-to-fit-clutch-vw-golf/)
- Criterios VW para el plato: se admite desgaste de las puntas del diafragma hasta la mitad de su espesor; plato con resortes dañados o remaches flojos se cambia; superficie de fricción sin surcos, aceite ni grasa; pernos de centrado del volante firmes [A] — [workshop-manuals.com, 0AJ vista clutch](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/clutch_control/clutch/assembly_overview_clutch/)
- Retén de flecha de mando: componente del mecanismo de desembrague con capítulo propio (0AJ y 02S comparten procedimiento) [A] — [workshop-manuals.com, 02S](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_02s/clutch_control/clutch_release_mechanism/assembly_overview_clutch_release_mechanism/)
- Retén trasero de cigüeñal en el 1.4 twincharger: requiere útil T10134 y medir con galgas/vernier [A] — [workshop-manuals.com](https://workshop-manuals.com/volkswagen/golf-mk6/power_unit/4-cylinder_injection_engine_(1.4_l_direct_injection_engine_turbocharger_and_supercharger)/enginecrankshaft_group_pistons/cylinder_block_gearbox_end/removing_and_installing_sealing_flange_on_gearbox_side/)
- Bimasa (si el coche lo trae): LuK lo revisa con la herramienta 400 0080 10 contra valores de repxpert.com; ZF advierte que medir el estado actual no permite predecir la vida restante; guías de Valeo incluyen "rastros de grasa o aceite" en la inspección visual [B] — [techtips.ie / LuK](https://www.techtips.ie/LuK/diagnosis-of-dmf-noises.pdf); [ZF Aftermarket](https://aftermarket.zf.com/en/aftermarket-portal/for-workshops/useful-tips/clutches/checking-the-dmf)
- Pedal/bomba de clutch: foristas describen la bomba (maestro) como falla común en VW (pedal que se queda abajo y vuelve al levantarlo con el pie); otros hallaron la pestaña del pedal rota; recomiendan revisar el pedal antes de cambiar la bomba y, para diagnosticar, abrir el purgador del esclavo y ver si sale líquido al pisar [B] — [Singletrack forum](https://singletrackworld.com/forum/off-topic/clutch-pedal-on-floor-vw-golf/); [mk5golfgti.co.uk](https://www.mk5golfgti.co.uk/forum/index.php/topic,133120.0/wap2.html)
- Caso iATN Golf 2013 TDI: pedal pegado al piso resuelto purgando aire [B] — [iATN](https://www.iatn.net/techhelp/53/1126/2013-volkswagen-golf-tdi-2-0l-hydraulics)

### Inferences
- Con la marcha fuera es buen momento para revisar su piñón y la corona del volante, y con las flechas colgadas revisar botas; el escape se desconecta en el procedimiento oficial, así que se puede revisar el flexible. (No hallé fuentes que documenten fallas típicas de estos puntos en el 1.4 TSI.)
- Si el volante resultara bimasa y no se dispone de la herramienta LuK, el criterio práctico es: grasa expulsada, juego/ruido evidente o coloración azul → cambiar.

### Gaps
- Sin fuente específica sobre bujes de cables de cambios, marcha, corona o flexible de escape como fallas conocidas del Golf Mk6 1.4 TSI.
- Sin valores numéricos de tolerancia (ángulo libre/basculación) del bimasa para este motor (están en REPXPERT, que requiere registro).

---

## 6. Tips y errores reportados

### Takeaway
Los errores que más se repiten: soltar los tornillos grandes del soporte de caja antes de tener el motor colgado, dejar que la caja cuelgue de la flecha de mando/disco, pisar el pedal con el esclavo suelto, engrasar de más las estrías, montar el disco al revés y forzar la separación en vez de liberar los casquillos guía y maniobrar alrededor del subchasis.

### Cited Findings
**Soporte del motor y bajada**
- No quitar antes de tiempo los tornillos grandes de 18 mm del soporte: puede caerse el lado del motor (Jetta Mk5 TDI 02Q) [B] — [MyTurboDiesel](https://myturbodiesel.com/d2/1000q/a5/transmission-removal-vw-jetta.htm)
- Al inclinar/bajar el conjunto "vigilar todas las líneas"; al empujar el motor hacia delante, cuidar que **compresor de A/C y alternador no toquen la línea de refrigerante y que el tubo de presión no toque el radiador**; poner un trapo entre el apoyo y el cárter [A] — [workshop-manuals.com, 0AJ desmontaje](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/gearbox_mechanicsoperation_constructiondiff./removing_and_installing_gearbox/removing_and_installing_gearbox_golf_2009_%3F_with_1.4l_engine_and_passat_2011_%3F/removing_gearbox/)
- Revisar la tensión de la barra soporte antes de meterse a trabajar [B] — [golfmk6.com](https://www.golfmk6.com/forums/index.php?threads/diy-clutch-replacement-lessons-learned.223531/)

**Separar y sacar la caja**
- Oficial: separar la caja de los **casquillos guía** empujándola hacia delante por la tapa de 6ª, inclinarla un poco hacia abajo, vigilar la placa intermedia del motor, guiar la brida derecha pasando volante y placa, y la brida izquierda pasando el soporte del subchasis [A] — [workshop-manuals.com, 0AJ desmontaje](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/gearbox_mechanicsoperation_constructiondiff./removing_and_installing_gearbox/removing_and_installing_gearbox_golf_2009_%3F_with_1.4l_engine_and_passat_2011_%3F/removing_gearbox/)
- Atorones típicos: flecha pegada, diferencial pegando en el subchasis, brida enganchada en el volante [B] — [MyTurboDiesel](https://myturbodiesel.com/d2/1000q/a5/transmission-removal-vw-jetta.htm)
- No forzar la caja al separarla: se puede dañar la campana [B] — [expertoautorecambios.es](https://www.expertoautorecambios.es/magazine/guia-paso-a-paso-como-cambiar-el-embrague-de-tu-coche-correctamente-4627)
- Hay un tornillo motor/caja **encima de la brida derecha** y otro(s) que solo salen con la caja ya apoyada en el gato; las cabezas pueden diferir de la ilustración [A] — [workshop-manuals.com, 0AJ desmontaje](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/gearbox_mechanicsoperation_constructiondiff./removing_and_installing_gearbox/removing_and_installing_gearbox_golf_2009_%3F_with_1.4l_engine_and_passat_2011_%3F/removing_gearbox/)
- Conector de la marcha: jalar ~3 mm la pestaña roja para que el seguro levante, sin romperla [A] — [PMM/Schaeffler](https://pmmonline.co.uk/technical/how-to-replace-a-clutch-on-a-volkswagen-golf/)
- Ahorra tiempo sacar esclavo y soporte de cables como unidades completas y guardarlos hacia el tablero/firewall [A] — [PMM/Schaeffler](https://pmmonline.co.uk/technical/how-to-fit-clutch-vw-golf/)

**Clutch**
- **No pisar el pedal** con el esclavo desmontado [A] — [workshop-manuals.com, 0AJ desmontaje](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/gearbox_mechanicsoperation_constructiondiff./removing_and_installing_gearbox/removing_and_installing_gearbox_golf_2009_%3F_with_1.4l_engine_and_passat_2011_%3F/removing_gearbox/)
- Disco: la leyenda del lado caja mira al plato/caja; el extremo corto del cubo hacia el plato; "Getriebeseite" = lado caja [A] — [workshop-manuals.com, 0AJ clutch](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/clutch_control/clutch/removing_and_installing_clutch/); [PMM/Schaeffler](https://pmmonline.co.uk/technical/how-to-fit-clutch-vw-golf/)
- Estrías: una pizca de grasa de alto punto de fusión **no cuprosa**, deslizar el disco para comprobar que corre libre (y que el kit es el correcto) y **limpiar el exceso** [A] — [PMM/Schaeffler](https://pmmonline.co.uk/technical/how-to-replace-a-clutch-on-a-volkswagen-golf/)
- Tornillos del plato: aflojar y apretar en diagonal y en pasos pequeños para no dañar los barrenos de centrado del plato ni los pernos del volante [A] — [workshop-manuals.com, 0AJ clutch](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/clutch_control/clutch/removing_and_installing_clutch/)
- Al montar, el peso de la caja debe descansar en el gato: **nunca debe soportarlo el cubo del disco** [B] — [Valeo, consejos de montaje de embragues](http://www.comercialsia.com/wp-content/uploads/2018/02/INFO-VALEO-EMBRAGUES.pdf); mismo consejo (no cargar la flecha de mando) [B] — [MyTurboDiesel](https://myturbodiesel.com/d2/1000q/a5/transmission-removal-vw-jetta.htm)
- Collarín: no lavarlo, solo limpiarlo; quitar la grasa vieja de horquilla y perno de bola y engrasar el perno con G 000 100 [A] — [workshop-manuals.com, 0AJ](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/clutch_control/clutch_release_mechanism/assembly_overview_clutch_release_mechanism/)
- 02S: retirar el tornillo de montaje de la horquilla **después** de instalar la caja [A] — [workshop-manuals.com, 02S](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_02s/clutch_control/clutch_release_mechanism/assembly_overview_clutch_release_mechanism/)
- Si se reutiliza el plato: marcar su posición respecto al volante para conservar el equilibrado [B] — [expertoautorecambios.es](https://www.expertoautorecambios.es/magazine/asi-se-cambia-el-embrague-226)

**Purga (solo si se abrió la hidráulica)**
- Oficial 0AJ: equipo a **2 bar**, sin prellenado; abrir purgador y sacar ~100 cm³; cerrar; accionar el pedal rápido de tope a tope 10–15 veces; abrir y sacar otros 50 cm³; cerrar; pisar varias veces. Si la caja de filtro tapa el purgador, quitarla completa [A] — [workshop-manuals.com, 0AJ purga](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/clutch_control/clutch_operation/bleeding_clutch_system/)
- ZF: mantener el pedal totalmente retraído durante la purga, usar la presión más baja posible (el líquido lento arrastra más aire); cita un máximo VW de 2.5 bar [B] — [ZF Aftermarket, bleeding clutch actuations](https://aftermarket.zf.com/en/aftermarket-portal/for-workshops/useful-tips/clutches/bleeding-clutch-actuations)
- Método manual (bloque purgador ECS con válvula check, coches 02Q): abrir el purgador solo 1/4 de vuelta con llave de 8 mm y bombear el pedal **a mano** hasta que salga sin burbujas [A] — [ECS Tuning blog](https://blog.ecstuning.com/6-speed-clutch-bleeder-block-installation/)

**Cables de cambios**
- Ajuste oficial 0AJ: caja en neutral; jalar hacia delante los seguros de las terminales de ambos cables y girarlos a la izquierda para bloquearlos abiertos; presionar hacia abajo la flecha selectora y trabarla con el pasador/varilla acodada; quitar la funda de la palanca y fijar la palanca con el pasador T10027 A a través de los orificios A y B; comprobar que los cables quedan sin tensión; girar los seguros a la derecha (el resorte los regresa); devolver la varilla acodada a su posición (hacia arriba), sacar el pasador y comprobar el funcionamiento [A] — [workshop-manuals.com, 0AJ ajuste del mando](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/gearbox_mechanicsoperation_constructiondiff./selector_mechanism/adjusting_selector_mechanism/)

**Batería y electrónica**
- Tras reconectar (manual Golf Mk5, misma plataforma): contacto ON/OFF, leer memoria de averías, corregir reloj, **abrir y cerrar por completo todos los vidrios eléctricos**, probar consumidores. El testigo ESP/TCS queda encendido y **se apaga solo al conducir recto a 15–20 km/h** (reactiva el sensor de ángulo G85) [A] — [workshop-manuals.com, reconexión de batería Golf Mk5](https://workshop-manuals.com/volkswagen/golf-mk5/vehicle_electrics/electrical_system/starter-current_supply-cc/disconnecting_and_reconnecting_battery/disconnecting_and_connecting_battery_battery_in_engine_compartment/reconnecting_battery/)
- Antes de desconectar: tener el código del radio si está codificado [A] — [workshop-manuals.com, 0AJ desmontaje](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/gearbox_mechanicsoperation_constructiondiff./removing_and_installing_gearbox/removing_and_installing_gearbox_golf_2009_%3F_with_1.4l_engine_and_passat_2011_%3F/removing_gearbox/)
- Si el testigo no se apaga, el ajuste básico del G85 se hace con VCDS desde el módulo de ABS, no desde dirección asistida [B] — [Ross-Tech Wiki, Golf 1K Brake Electronics](https://wiki.ross-tech.com/wiki/index.php/VW_Golf_(1K)_Brake_Electronics_(MK60)); [mk5golfgti.co.uk](https://www.mk5golfgti.co.uk/forum/index.php/topic,111188.0/wap2.html)

### Inferences
- Los avisos de foros sobre "proteger el collarín hidráulico" y "reset del plato SAC" provienen de coches 02Q/TDI; para 0AJ/02S el equivalente práctico es no doblar la tubería del esclavo, no pisar el pedal y montar horquilla/collarín bien enganchados en el resorte de retención.
- La calcomanía de montaje del kit (LuK/Sachs/Valeo) manda sobre cualquier foro en cuanto a si el plato es autoajustable y cómo tratarlo.

### Gaps
- Tornillo de cubo: no encontré fuente legible sobre si el apriete final se da con ruedas en el piso o en el aire para el tornillo de 12 puntas del Mk6 (lo debe cubrir la tabla oficial de pares).
- Sin fuente Mk6 sobre adaptación de cuerpo de aceleración tras desconectar batería.
- Sin técnica documentada (PQ35) para casquillos guía muy pegados más allá de "palanquear con cuidado sin forzar la campana".
- No pude leer el contenido completo de los hilos "Lessons Learned" de golfmk6.com y golfmkv.com (403), que son las mejores recopilaciones de errores en PQ35.

---

## 7. Guías completas recomendables y qué tanto se parecen a un Mk6 1.4 TSI

### Takeaway
La única guía completa, pública y exacta para este coche es el manual VW de la 0AJ/02S del Golf Mk6 en workshop-manuals.com; los artículos LuK "Clutch Clinic" de PMM son el mejor complemento práctico para cajas con horquilla; los DIY de foros PQ35 son de GTI/TDI con 02Q y sirven para la parte de carrocería/soportes pero no para el mecanismo de clutch.

### Cited Findings
- **Coincidencia alta** — Manual VW Golf Mk6, caja 0AJ con motor 1.4 l: herramientas, desmontaje, montaje, pares; capítulos de clutch, purga, ajuste de cables y aceite [A] — [workshop-manuals.com, índice 0AJ Golf Mk6](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/)
- **Coincidencia alta (si la caja es 02S)** — Manual VW Golf Mk6, caja 02S [A] — [workshop-manuals.com, 02S datos técnicos](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_02s/technical_data/)
- **Coincidencia media-alta** — PMM/Schaeffler "How to fit a clutch on a VW Golf" (Golf 1.6 FSI BLF, PQ35, caja con horquilla y esclavo externo, 3.7 h): misma arquitectura de batería/caja de aire/soportes/péndulo [A] — [pmmonline.co.uk](https://pmmonline.co.uk/technical/how-to-fit-clutch-vw-golf/)
- **Coincidencia media** — PMM/Schaeffler "How to replace a clutch on a VW Golf" (Golf sin especificar, 4 h; muestra el truco de sacar la brida con Allen de 6 mm) [A] — [pmmonline.co.uk](https://pmmonline.co.uk/technical/how-to-replace-a-clutch-on-a-volkswagen-golf/)
- **Coincidencia media (02Q, GTI Mk6)** — golfmk6.com "DIY Clutch Replacement: Lessons Learned" [B, no legible por bots] — [golfmk6.com](https://www.golfmk6.com/forums/index.php?threads/diy-clutch-replacement-lessons-learned.223531/)
- **Coincidencia media (02Q, Mk5/Mk6 GTI/GLI)** — VWVortex "So you want to DIY your clutch!?" y "MKVI Clutch DIY" [B] — [vwvortex.com](https://www.vwvortex.com/threads/so-you-want-to-diy-your-clutch.9041905/); [vwvortex.com](https://www.vwvortex.com/threads/mkvi-clutch-diy.6901397/)
- **Coincidencia media (02Q, Jetta Mk5 TDI)** — MyTurboDiesel "Jetta clutch and transmission removal" [B] — [myturbodiesel.com](https://myturbodiesel.com/d2/1000q/a5/transmission-removal-vw-jetta.htm)
- Video "Mk5/6 GTI/GLI Transmission removal + installation" (02Q) [B, no visto] — [YouTube](https://www.youtube.com/watch?v=ttf7oSzR66I)
- **Coincidencia baja** — VWVortex "Transmission Removal Clutch Replacement diy Quick Version": menciona caja de transferencia, es decir un 4Motion/R32 [B] — [vwvortex.com](https://www.vwvortex.com/threads/transmission-removal-clutch-replacement-diy-quick-version.4045505/)
- DIY de soportes para Mk6 TSI (motor, caja y péndulo; 2.0T) [B, no legible] — [golfmk6.com, DIY TSI Mount package](https://www.golfmk6.com/forums/showthread.php?t=40549)
- Español: consejos generales de montaje Valeo (PDF) y hilos de AreaVAG / Club Seat Toledo (no específicos de 1.4 TSI) [B] — [Valeo vía Comercial SIA](http://www.comercialsia.com/wp-content/uploads/2018/02/INFO-VALEO-EMBRAGUES.pdf); [AreaVAG](https://www.areavag.com/foro/archive/index.php/t-47613.html)

### Inferences
- Para el dueño conviene imprimir los capítulos 0AJ (o 02S) del manual y usar los artículos PMM como "fotos" del proceso.

### Gaps
- No localicé ningún video ni write-up en español (México/España) específico de Golf Mk6/A6 1.4 TSI manual; tampoco pude verificar contenidos de YouTube (Humble Mechanic, Deutsche Auto Parts).
- No verifiqué Briskoda, SEATCupra, uk-mkivs (para PQ35) ni vwgolf.org.au: las búsquedas no devolvieron hilos de 1.4 TSI con 0AJ/02S.

---

## 8. Seguridad: riesgos concretos al trabajar bajo el coche con la caja en un gato

### Takeaway
Los riesgos documentados son: caída del conjunto motor-caja si se sueltan soportes sin tenerlo colgado, torres mal apoyadas (puntos que se doblan, subchasis de aluminio, tanque), y una caja de 40–45 kg que se engancha en subchasis/volante y puede resbalar del gato.

### Cited Findings
- Soltar antes de tiempo los tornillos de 18 mm del soporte puede dejar caer el lado del motor [B] — [MyTurboDiesel](https://myturbodiesel.com/d2/1000q/a5/transmission-removal-vw-jetta.htm)
- Apoyar solo en los pinch welds marcados; hay puntos donde las torres "pueden resbalar"; el aluminio puede romperse; revisar que el punto no esté aplastado [A] — [1A Auto](https://www.1aauto.com/how-to-raise-support-10-14-volkswagen-gti/video/46861)
- Los puntos de gato de fábrica se doblan sin adaptador [B] — [SEATCupra.net](https://www.seatcupra.net/forums/threads/safe-jack-lift-points-chassis.472743/latest)
- El peso es de 39–44.5 kg (0AJ/02S) y la maniobra exige inclinar la caja y librar subchasis, volante y placa intermedia; el manual pide alinear y sujetar la caja al soporte del gato (gancho en un rebaje del diferencial) antes de sacar los últimos tornillos [A] — [skodabook.ru](https://www.skodabook.ru/en/Superb/B6/transmission/gearbox/specifikacii-ruchnoy-korobki-pereklyucheniya-peredach-i-scepleniya); [workshop-manuals.com, 0AJ desmontaje](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/gearbox_mechanicsoperation_constructiondiff./removing_and_installing_gearbox/removing_and_installing_gearbox_golf_2009_%3F_with_1.4l_engine_and_passat_2011_%3F/removing_gearbox/)
- Ganchos de la barra soporte con capacidad ≥ 1000 lb y comprobar la tensión antes de trabajar [B] — [VWVortex, MKVI Clutch DIY](https://www.vwvortex.com/threads/mkvi-clutch-diy.6901397/)
- Una guía general recomienda llevar el coche al taller si no se puede soportar la caja con seguridad [B] — [garageboy.com](https://www.garageboy.com/how-to-replace-a-clutch-yourself/)
- Desconectar el negativo de batería con el contacto apagado antes de tocar la marcha [A] — [workshop-manuals.com, 0AJ desmontaje](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/gearbox_mechanicsoperation_constructiondiff./removing_and_installing_gearbox/removing_and_installing_gearbox_golf_2009_%3F_with_1.4l_engine_and_passat_2011_%3F/removing_gearbox/)

### Inferences
- Medidas razonables derivadas: cuatro apoyos (torres delanteras + calzas traseras o cuatro torres), dejar las ruedas quitadas bajo los estribos como respaldo, amarrar la caja al gato con cincho, nunca meter el cuerpo bajo la caja mientras se separa, y tener al ayudante estabilizando.

### Gaps
- No encontré reportes de accidentes concretos en este trabajo en PQ35 ni recomendaciones oficiales VW para hacerlo sin elevador (el manual asume elevador y gato V.A.G 1383 A).
