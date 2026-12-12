# Hoja de procedimiento: clutch y tres soportes, Golf Mk6 1.4 TSI manual

**Seguridad:** al quitar el soporte de caja el motor queda colgado de la barra soporte; nunca te metas debajo de un carro sostenido solo por un gato.

"VW" = manual de taller VW (copia pública en workshop-manuals.com, "WM"). "Sin confirmar" = no verificado para tu carro.

## 1. Antes de empezar

1. **Identifica la caja.** Son tres letras troqueladas en la carcasa junto a la fecha (ej. "FVG 12 11 2"; la posición solo sale en las figuras del manual) y repetidas en la etiqueta de datos del vehículo.

| Caja | Letras (tabla VW 2011, Golf 2009►) | Motor |
|---|---|---|
| 0AJ (MQ200-6F) | KRG, LHY, MHU | 1.4 de 90 kW (122 hp) |
| 02S (MQ250-6F) | MCB | 1.4 de 90 kW (122 hp) |
| 02S (MQ250-6F) | KWB | 1.4 de 118 kW (160 hp) |

   Con 160 hp VW solo lista 02S; con 122 hp puede ser cualquiera. La tabla es europea y de 2011: un 2013 puede traer letras que no aparecen. Pista visual (deducida del procedimiento): la 02S lleva un soporte extra ("gearbox support") que se quita antes del esclavo.
2. **Por qué importa:** cambian el kit de clutch (0AJ convencional; 02S autoajustable en LuK y Sachs, según catálogo), las herramientas, lo que desmontas, el aceite y el peso.
3. **Volante.** Sabido: el capítulo VW de la 02S del Mk6 solo documenta clutch "con volante simple" y un catálogo inglés solo lista bimasas para DSG7. No sabido: VW no lo afirma para CAXA/CAVD; el bimasa LuK 415 0702 10 "para caja manual" cita esas letras de motor pero en Tiguan/Q3/Sharan, y el 415 0506 09 aparece para Golf VI 118 kW sin decir manual o DSG. Lo confirmas al ver el volante o por VIN.
4. **Trampa DSG:** el LuK 602 0006 00 (con bimasa 415 0680 09 y tornillos 411 0007 10) es doble clutch seco de DSG7, y los "volante bimasa Golf 1.4 TSI" de Mercado Libre son para DSG7. No sirven.
5. **Lo que el procedimiento oficial NO pide:** bajar el subchasis; sacar las flechas del cubo (solo se desatornillan de las bridas y se amarran arriba); desconectar el esclavo (es externo, con horquilla y collarín mecánico; se aparta con su tubería, así que no purgas); vaciar el aceite. En la 02S ni la marcha se saca.

Fuentes: [WM letras 0AJ](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/technical_data/identification_codes_assembly_allocation_ratios_and_capacities/identification_codes_assembly_allocation_ratios_and_capacities_golf_2009_%3F/) · [WM letras 02S](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_02s/technical_data/identification_code_assembly_allocation_ratios_and_capacities/identification_codes_assembly_allocation_gear_ratios_and_capacities_golf_2009%3F/) · [WM identificación](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/technical_data/identification/gearbox_identification/) · [WM clutch 02S](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_02s/clutch_control/clutch/) · [catálogo carsparesltd](https://www.carsparesltd.com/volkswagen-golf-1.4-petrol-2011/catalogue/clutch-parts-flywheels-clpt-cl) · [LuK 415 0702 10](https://modernautoparts.co.za/products/dual-mass-flywheel-audi-a1-a3-q3-vw-14-tsi-2008-2016-415070210) · [LuK 602 0006 00](https://www.autodoc.co.uk/luk/971765)

## 2. Herramientas

| Herramienta (n.º VW → equivalente genérico) | Medida o dato | Estado |
|---|---|---|
| Barra soporte de motor (10-222A con adaptadores /3 y /8 y escuadra T10346 → barra universal sobre los largueros superiores) | Escuadra con tornillo M6×80 en el barreno trasero de la base de batería; ganchos de 1000 lb o más (foro) | Confirmado |
| Gato de transmisión con cuna inclinable y cincho (3282 sobre V.A.G 1383A) | Placa 3282/31 y gancho 3282/49 (solo 0AJ); placa 3282/39 y perno 3282/29 (solo 02S) | Confirmado |
| Apoyo para empujar el motor al frente (3300A → puntal o cincho) | Trapo entre apoyo y cárter | Útil VW confirmado; equivalente sin confirmar |
| Centrador de disco (3190A o T10086 → universal) | — | Confirmado |
| Bloqueo de volante (3067 para el plato, T10044 para el volante → bloqueo universal de corona) | — | Confirmado |
| Compresor de plato autoajustable (LuK 400 0237 10 → Laser 7027; ZF 4200 080 561) | Solo 02S con kit LuK SAC o Sachs XTend; el Valeo 828013 dice no necesitarlo | Confirmado por fabricante |
| Torquímetros y goniómetro (V.A.G 1331, 1332, 1756) | 5–50 Nm y 40–200 Nm | Confirmado |
| Puntas XZN (multipunto) | Tornillos de flecha M8 o M10; tapón 0AJ (punta VW 3357) | Uso confirmado; medida de punta sin confirmar |
| Dado de 24 mm, 12 puntas (T10361) | Tornillo de cubo, solo si sacas una flecha | Confirmado |
| Dado de 18 mm | Soporte de caja y campana en GTI Mk6 (02Q) | Sin confirmar en 1.4 TSI |
| Dados de 10, 13 y 16 mm | Soporte derecho en GTI 2010 | Sin confirmar en 1.4 TSI |
| Torx T25 y Allen 5 mm largo | Toma y caja de filtro de aire Mk6 (guía ECS) | Sin confirmar en 1.4 TSI |
| Perno para fijar la palanca (T10027A → perno o broca justa) | — | Útil VW confirmado |
| Peine de roscas | Barrenos de tornillos autofrenantes | Confirmado |
| Manguera de 600 mm × 10 mm exterior con embudo y recipiente graduado de 3 L | Solo 02S, si repones aceite | Confirmado |
| Tornillo M8×35 | Solo 02S: sujeta la horquilla al montar | Confirmado |
| Maneral largo (unos 600 mm) | Tornillo M14 del péndulo (foro Mk5 GTI) | Anécdota |
| Purgador a presión de 2 bar (VAS 5234) y llave de 8 mm | Solo si abres la hidráulica | Equipo confirmado; llave sin confirmar |

**Pesos:** 0AJ 39–39.5 kg; 02S 44.5 kg (ficha de servicio Škoda Superb B6, mismas cajas).

**Altura:** ninguna fuente dio una altura medida de torres para sacar la caja por debajo de este carro; el manual asume elevador. No sé si tus torres de 42 cm alcanzan. Antes de aflojar nada, mide el alto de la campana más la cuna de tu gato y unos centímetros de maniobra (regla de foros de otros carros). Si no cabe, consigue torres más altas: tus gatos suben más, pero no sostienen. Apoya las torres en los refuerzos del estribo marcados con flechas (video de GTI).

Fuentes: [WM herramientas 0AJ](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/gearbox_mechanicsoperation_constructiondiff./removing_and_installing_gearbox/removing_and_installing_gearbox_golf_2009_%3F_with_1.4l_engine_and_passat_2011_%3F/) · [WM herramientas 02S](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_02s/gearbox_mechanicsoperation_constructiondiff./removing_and_installing_gearbox/removing_and_installing_gearbox_golf_2009_%3F_with_1.4_l_engine/) · [Laser 7027](https://www.lasertools.co.uk/items/pdf/products/7027_Instructions.pdf) · [pesos, skodabook](https://www.skodabook.ru/en/Superb/B6/transmission/gearbox/specifikacii-ruchnoy-korobki-pereklyucheniya-peredach-i-scepleniya) · [1A Auto, puntos de apoyo](https://www.1aauto.com/how-to-raise-support-10-14-volkswagen-gti/video/46861) · [1A Auto, soporte derecho GTI](https://www.1aauto.com/how-to-replace-passenger-engine-mount-2010-volkswagen-gti/video/43632) · [foro golfmk6](https://www.golfmk6.com/forums/index.php?threads/diy-clutch-replacement-lessons-learned.223531/) · [ECS, purgador](https://blog.ecstuning.com/6-speed-clutch-bleeder-block-installation/)

## 3. Refacciones y tornillos de un solo uso

**Kits de clutch** (datos de catálogo "solo como guía"; VW pide elegir disco y plato por letras de motor y cambiarlos juntos):

| Caja | Kits listados | Rarezas del catálogo |
|---|---|---|
| 0AJ / MQ200 (CAXA) | LuK 623 3755 00 (230 mm); LuK RepSet Pro 623 3755 21 (230 mm); Sachs 3000 950 072 (220 mm, con collarín); Valeo 832204 (228 mm, con collarín) | Tres diámetros para el mismo carro; el 623 3755 21 dice "con cilindro esclavo" (sería el externo; verifícalo) |
| 02S / MQ250 (CAXA, CAVD, CTHD) | LuK SAC 623 3422 00 (230 mm, autoajustable); Sachs XTend 3000 970 082 (228 mm); Valeo 828013 HEC (228 mm) | La ficha del Valeo 828013 nombra "LHY", que VW da como letra de 0AJ |

En Mercado Libre México los kits "Golf A6 1.4 TSI 2013" rondaban $5,400–7,000 MXN (resultados de búsqueda, dic. 2026). El anuncio "Sachs 623371700" trae un número con formato LuK: pide foto de la etiqueta.

**Tornillos de un solo uso (VW):**
- Los de los soportes: consola a caja, soporte de caja, soporte de motor, los tres del péndulo (M10×35, M10×75, M14×1.5×70) y, solo 02S, los del "gearbox support".
- Los 12 de flecha a brida con sus placas de seguridad.
- Los del volante, si lo quitas.
- Solo 0AJ: los de horquilla y manguito guía.
- Seguros de los cables de cambios; solo 02S: tuerca de la palanca selectora y O-ring del perno pivote si vacías el aceite.
- Tornillo de cubo y tuercas de rótula, solo si las desmontas.
- Cualquier tornillo o tuerca autofrenante.

Números candidatos, **sin confirmar** para Mk6 1.4 TSI: soportes N 105 524 02 (con N 905 969 06); péndulo a subchasis N 105 580 02; flecha a brida N 911 082 01 (M8×48, catalogado para Mk4); cubo WHT005437A (M16×1.5×70).

**Soportes (candidatos, sin confirmar; lee el número grabado en tu pieza o pide por VIN):**
- Derecho de motor, 1K0 199 262: sufijo CN (hidráulico; listado para Golf VI Cabrio 1.4 TSI 160 hp y TDI, no para el hatchback de 122 hp).
- De caja, 1K0 199 555: sufijo AC en catálogos de 1.4 TSI; otro catálogo da L, M y N para CAXA; el Q es de GTI/TDI. Hay variantes de 6 y 7 tornillos (foro Mk5 GTI).
- Péndulo, 1K0 199 855: sufijos AG (pieza usada de 1.4 TSI CAVD) y BD (anuncio); BJ y BB son de 1.8 TSI/TDI/GTI.

**Líquidos:** aceite de caja 0AJ 2.2 L; 02S 1.9 L tras vaciar (2.1 L en seco). Solo hace falta si hubo pérdida. Grasa de estrías VW G 000 100 (LuK: alto punto de fusión, sin cobre); grasa MoS2 (02S); líquido de frenos VW 501 14 solo si abres la hidráulica.

**Revisa con la caja fuera:** collarín, horquilla, perno de bola y manguito guía; retén de la flecha de mando; brida del retén trasero del cigüeñal (solo si fuga: es unidad completa y pide el útil T10134); cara y pernos de centrado del volante; casquillos guía; placa intermedia; botas de flechas. También la corona del volante y el piñón de la marcha, que el informe previo de VCDS y cadena lista como posibles fuentes de ruido.

Fuentes: [catálogo carsparesltd](https://www.carsparesltd.com/volkswagen-golf-1.4-petrol-2011/catalogue/clutch-parts-flywheels-clpt-cl) · [Mercado Libre](https://listado.mercadolibre.com.mx/clutch-golf-2013-tsi) · [ECS, tornillos de soportes](https://www.ecstuning.com/Volkswagen-Golf/Engine/Mount/OE/Hardware/) · [IDParts N 911 082 01](https://www.idparts.com/axle-bolt-inner-oem-all-speed-n91108201-p-1286.html) · [Lemförder 1K0 199 262 CN](https://spareto.com/products/lemforder-engine-mounting/35751-01) · [Febi 1K0 199 555 AC](https://www.autodoc.co.uk/febi-bilstein/1887985) · [Autodoc AT, soporte de caja](https://www.auto-doc.at/autoteile/getriebelagerung-10872/vw/golf/golf-vi-5k1/29992-1-4-tsi) · [1K0 199 855 AG](https://globalparts.co.uk/mounts-brackets-hardware/1K0199855AG/vw-golf-mk6-engine-gearbox-mount-pendulum-support-1-4-tsi-cavd-cnwa-1k0199855ag) · [foro mk5golfgti](https://www.mk5golfgti.co.uk/forum/index.php/topic,133709.5/wap2.html) · [WM capacidades 0AJ](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/technical_data/identification_codes_assembly_allocation_ratios_and_capacities/identification_codes_assembly_allocation_ratios_and_capacities_golf_2009_%3F/)

## 4. Tabla de torques — clutch y caja

Fuente: manual VW en WM, Golf Mk6 ("Golf 2009►") con motor 1.4 l; capítulos de caja 0AJ y 02S, tren de rodaje, sistema eléctrico (1.4 de 90 kW con MQ200-6F) y motor 1.4 TSI. Valores para roscas sin aceite.

| Unión | Torque | ¿Tornillo nuevo? | Notas |
|---|---|---|---|
| Plato a volante | M6: 13 Nm; M7: 20 Nm | — | En diagonal y por pasos; 0AJ y 02S |
| Volante a cigüeñal | 60 Nm + 90° | Sí (la página CAXA dice "Renew"; la de CAVD no lo imprime) | Solo si lo quitas |
| Caja a motor, M12 | 80 Nm | No | 0AJ y 02S |
| Caja a motor, M10×50 | 40 Nm | No | 2 piezas |
| Tornillos M12 que sujetan la marcha | **80 Nm** (capítulo de caja 0AJ) **vs 75 Nm** (capítulo eléctrico, 1.4 de 90 kW con MQ200-6F) | No | Conflicto entre capítulos VW. 02S: M12×150 a 80 Nm; el M12×55 remite al capítulo eléctrico, que no tiene página para 1.4 de 118 kW (la del 1.8 TSI da 80 Nm) |
| Marcha: tuerca B+ M8 / retenedor de cables M8 | 15 Nm / 23 Nm | No | — |
| Flechas a brida de la caja | M8: 40 Nm; M10: 70 Nm | Sí, con placas nuevas | Preaprieta a 10 Nm en diagonal; mide tu tornillo |
| Cilindro esclavo | 20 Nm | No | — |
| Horquilla y manguito guía (solo 0AJ) | 5 Nm + 90° | Sí | — |
| Perno de bola de la horquilla | 20 Nm (0AJ); 25 Nm (02S) | — | Con grasa G 000 100 |
| Soporte de cables a caja | 20 Nm | No | 3 tornillos |
| Tuerca de la palanca selectora | 23 Nm | Sí en 02S; autofrenante en 0AJ | — |
| Interruptor de reversa F4 | 20 Nm | — | — |
| Tapón de aceite 0AJ | 25 Nm (multipunto); 30 Nm (Allen) | — | — |
| Tapones de aceite 02S | 35 Nm | — | Llenado y vaciado |
| Batería | Terminales 6 Nm; abrazadera M8 35 Nm | — | — |
| Ruedas | 120 Nm | — | 30 Nm en cruz en el aire; final en el piso |
| Tornillo de cubo (**solo si las desmontas**) | Con nervaduras bajo la cabeza: 70 Nm en el aire y +90° en el piso. Sin nervaduras: 200 Nm y +180° | Sí | No lo aflojes más de 90° con el carro en el piso |
| Tuercas de rótula inferior (**solo si las desmontas**) | 60 Nm (brazo de fundición); 100 Nm (lámina o aluminio forjado) | Sí | — |
| Soportes y péndulo | Ver sección 5 | Sí | — |

Donde no hay valor específico, el capítulo del 1.4 TSI da M6 10 Nm, M8 20 Nm, M10 45 Nm y M12 60 Nm.

Fuentes: [WM torques 0AJ](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/gearbox_mechanicsoperation_constructiondiff./removing_and_installing_gearbox/removing_and_installing_gearbox_golf_2009_%3F_with_1.4l_engine_and_passat_2011_%3F/specified_torques/) · [WM torques 02S](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_02s/gearbox_mechanicsoperation_constructiondiff./removing_and_installing_gearbox/removing_and_installing_gearbox_golf_2009_%3F_with_1.4_l_engine/specified_torques/) · [WM marcha](https://workshop-manuals.com/volkswagen/golf-mk6/vehicle_electrics/electrical_system/starter-current_supply-cc/starter_vehicles_with_manual_gearbox/starter_vehicles_with_1.4_l_90kw_tsi_engine_and_manual_gearbox_mq200-6f/assembly_overview/) · [WM clutch 0AJ](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/clutch_control/clutch/assembly_overview_clutch/) · [WM volante CAXA](https://workshop-manuals.com/volkswagen/golf-mk6/power_unit/4-cylinder_injection_engine_%281.4_l_direct_injection_engine_turbocharger%29/enginecrankshaft_group_pistons/removing_and_installing_sealing_flanges_and_flywheel_or_drive_plate/assembly_overview/) · [WM flechas](https://workshop-manuals.com/volkswagen/golf-mk6/running_gear_axles_steering/front_suspension_drive_shafts/removing_and_installing_drive_shafts/removing_and_installing_drive_shaft_with_constant_velocity_joint/) · [WM tornillo de cubo](https://workshop-manuals.com/volkswagen/golf-mk6/running_gear_axles_steering/front_suspension_drive_shafts/removing_and_installing_drive_shafts/loosening_and_tightening_twelve-point_head_bolt_with_ribbing_securing_drive_shaft/) · [WM desembrague 0AJ](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/clutch_control/clutch_release_mechanism/assembly_overview_clutch_release_mechanism/) · [WM desembrague 02S](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_02s/clutch_control/clutch_release_mechanism/assembly_overview_clutch_release_mechanism/) · [WM batería](https://workshop-manuals.com/volkswagen/golf-mk6/vehicle_electrics/electrical_system/starter-current_supply-cc/removing_and_installing_battery/vehicles_with_battery_in_engine_compartment/assembly_overview_battery_in_engine_compartment/)

## 5. Tabla de torques — soportes

Fuente: manual VW en WM, capítulo "Assembly mountings" del 1.4 TSI turbo (CAXA; Golf, Golf Plus, Eos, Scirocco; edición 07.2015), con valores idénticos en el 1.4 TSI turbo y compresor (CAVD/CTHD; edición 02.2016). Lado caja: capítulos 0AJ y 02S, "Golf 2009► con motor 1.4 l". Péndulo: tren de rodaje del Golf Mk6. Todos son tornillos de estiramiento.

| Unión (letra del diagrama VW) | Torque | ¿Tornillo nuevo? | Notas |
|---|---|---|---|
| Soporte de motor: tirante auxiliar (A) | 20 Nm + 90° | Sí | 2 tornillos |
| Soporte de motor a carrocería (B) | 40 Nm + 90° | Sí | 2 tornillos |
| Soporte de motor al bracket del motor (C) | 60 Nm + 90° | Sí | 2 tornillos |
| Soporte de caja a carrocería (A) | 40 Nm + 90° | Sí | No se tocan para sacar la caja |
| Soporte de caja a consola de la caja (B) | 60 Nm + 90° | Sí | Los que quitas para bajar la caja |
| Consola a la caja | 40 Nm + 90° | Sí | 0AJ y 02S |
| "Gearbox support" a caja y consola (solo 02S) | 20 Nm + 90° | Sí | Primero todos a mano |
| Péndulo a caja (M10×35 y M10×75) | **Clase 10.9: 50 Nm + 90°. Clase 8.8: 40 Nm + 90°** | Sí | Lee la clase en la cabeza del tornillo; el capítulo de tren de rodaje solo da 50 Nm + 90° |
| Péndulo a subchasis (M14×1.5×70) | 100 Nm + 90° | Sí | Se aprieta después de los de la caja |

- **Conflicto de rótulos:** las páginas "Specified torques" de 0AJ y 02S llaman a los tornillos de 60 Nm + 90° "…to body" (a carrocería). La vista general de la 02S y el capítulo de motor los dan como soporte a consola, con 40 Nm + 90° a carrocería. El texto de desmontaje respalda esta segunda lectura, que es la de la tabla.
- Qué tornillo es A, B o C se leyó de los diagramas; los nombres en palabras vienen del capítulo 1.8/2.0 TSI.

Fuentes: [WM soportes 1.4 TSI CAXA](https://workshop-manuals.com/volkswagen/golf-mk6/power_unit/4-cylinder_injection_engine_%281.4_l_direct_injection_engine_turbocharger%29/engine_assycylinder_blockcrankcase/removing_and_installing_engine_%28golf_golf_plus_eos_scirocco%29/assembly_mountings/) · [WM soportes 1.4 TSI CAVD/CTHD](https://workshop-manuals.com/volkswagen/golf-mk6/power_unit/4-cylinder_injection_engine_%281.4_l_direct_injection_engine_turbocharger_and_supercharger%29/engine_assycylinder_blockcrankcase/assembly_mountings/assembly_overview_assembly_mountings_%28touran_golf_plus_eos_scirocco_golf_golf_cabriolet%29/) · [WM soportes 02S](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_02s/gearbox_mechanicsoperation_constructiondiff./assembly_overview_assembly_mountings/) · [WM subchasis y péndulo](https://workshop-manuals.com/volkswagen/golf-mk6/running_gear_axles_steering/front_suspension_drive_shafts/subframe_anti-roll_bar_suspension_links/assembly_overview_subframe_anti-roll_bar_suspension_links/)

## 6. Pasos — sacar la caja y cambiar el clutch

**Desmontaje**
1. Ten el código del radio si es codificado. Apaga el contacto y desconecta el negativo de la batería.
2. Quita cubierta de motor y caja de filtro de aire si estorban, la batería y su base.
3. Cables de cambios: quita el seguro y saca el cable de la palanca selectora; quita la palanca de reenvío con su terminal (solo 02S: es de plástico y se libera presionando un seguro) y la palanca selectora (tuerca). Desatornilla el soporte de cables y amárralos arriba.
4. Esclavo: saca la tubería de su retenedor. (Solo 02S) quita antes el "gearbox support". Desatornilla el esclavo y amárralo a un lado con la tubería conectada. Ya no pises el pedal.
5. Quita el cable de masa, el tornillo superior de la marcha y los tornillos superiores motor–caja. (Solo 02S) la marcha se queda: desconéctala; sus tornillos salen después.
6. Monta la barra soporte: escuadra en el barreno trasero de la base de batería, barra sobre los largueros superiores (no sobre la lámina atornillada de las salpicaderas), ganchos a la argolla izquierda del motor y a la escuadra. Toma el peso con los husillos.
7. Sube el carro a torres. Quita cubrecárter y lodera delantera izquierda: parte baja (solo 0AJ) o completa (solo 02S).
8. Desconecta el interruptor de reversa F4 y, si hay start-stop, el sensor de neutral G701. (Solo 0AJ) saca la marcha y desconecta el sensor de aceite G266.
9. Suelta el cable de la sonda lambda, separa el escape del motor y quita su soporte del subchasis.
10. (Solo 02S) quita además: sensor de nivel G78 del brazo, bomba de refrigerante V50 (mangueras cerradas), tubo y manguera izquierda de aire de carga, tapita del volante tras la brida derecha y protector térmico de flecha, si los trae.
11. Desatornilla las dos flechas de las bridas, súbelas y amárralas. Quita el péndulo. (Solo 02S: péndulo primero; flecha izquierda antes que la derecha.)
12. (Solo 0AJ) quita el tornillo motor–caja "A", encima de la brida derecha.
13. Quita los tornillos que unen el soporte de caja con la consola. Baja ese lado con el husillo cuidando todas las líneas y quita la consola de la caja.
14. Empuja el motor al frente (VW: apoyo 3300A contra el cárter, con trapo). El compresor de A/C y el alternador no deben tocar la línea de refrigerante, ni el tubo de presión el radiador.
15. Coloca el gato de transmisión y amarra la caja. Quita los tornillos motor–caja restantes (solo 02S: los cercanos al cárter y al final el "A" de la brida derecha).
16. Separa la caja de los casquillos guía. Empuja la punta de 6ª al frente y gírala un poco hacia abajo; pasa la brida derecha junto al volante y la placa intermedia, y la izquierda junto al soporte del subchasis. Baja.

**Clutch**
17. Bloquea el volante. Afloja los tornillos del plato en diagonal y poco a poco. Saca plato y disco.
18. Revisa el volante (sin surcos, aceite ni grasa; pernos de centrado firmes) y lo listado en la sección 3. Si quitas el volante: tornillos nuevos, 60 Nm + 90°.
19. Mecanismo de desembrague. (Solo 0AJ) quita los tornillos y saca horquilla, collarín y manguito guía juntos; limpia la grasa vieja, engrasa el perno de bola y monta con tornillos nuevos. (Solo 02S) desengancha el resorte y saca horquilla y collarín; revisa el manguito guía y su O-ring; grasa MoS2 en el contacto horquilla–collarín; sujeta la horquilla con el tornillo de montaje o un M8×35. No laves el collarín.
20. Estrías de la flecha de mando: límpialas, pon una capa muy fina de grasa, desliza el disco hasta que corra libre y quita el exceso.
21. Disco: (0AJ) el letrero "lado caja" (Getriebeseite) o el extremo corto del cubo va hacia el plato; (02S) la jaula de resortes va hacia el plato. Céntralo.
22. Plato: limpia solo su superficie de contacto y asiéntalo en los pernos de centrado. Aprieta en diagonal y por pasos (13 o 20 Nm). (Solo 02S con kit autoajustable) comprime el plato con la herramienta solo hasta que la carcasa asiente pareja en el volante, y entonces aprieta.

**Montaje**
23. Repasa con peine de roscas los barrenos de tornillos autofrenantes. Verifica los casquillos guía en el bloque y la placa intermedia asentada.
24. Con el motor empujado al frente y un ayudante, sube la caja paralela al motor; su peso va en el gato, nunca colgando del disco. Mete primero los tornillos inferiores y retira el gato.
25. Alinea el conjunto con el husillo (solo 02S: sube hasta que la caja toque de lleno el soporte izquierdo). Monta consola y soporte de caja con tornillos nuevos y revisa la alineación (sección 7, paso 7). No quites la barra hasta que ambos soportes laterales estén al torque.
26. Esclavo y tubería en su retenedor. (Solo 02S) monta el "gearbox support" con tornillos nuevos y retira el tornillo que sujetaba la horquilla.
27. Tornillos superiores motor–caja, marcha, F4; péndulo con tornillos nuevos (primero a la caja); escape y cable lambda; flechas con tornillos y placas nuevas; sensores; (solo 02S) G78, V50 y aire de carga.
28. Cables: soporte, palanca selectora (su hueco alineado con la estría maestra), palanca de reenvío, perno engrasado, seguros nuevos. No intercambies las terminales.
29. Ajuste de cables: caja en neutral. Jala al frente los seguros de ambas terminales y gíralos a la izquierda. Presiona hacia abajo la flecha selectora y trábala con su varilla acodada. Quita la funda de la palanca y fíjala con el perno por los orificios A y B. Con los cables sin tensión, gira los seguros a la derecha. Regresa la varilla (0AJ: apuntando arriba; 02S: hacia atrás), saca el perno y prueba todas las velocidades.
30. Aceite. (Solo 0AJ) el nivel correcto llega al borde inferior del orificio de llenado; si repones, gira la caja 2 minutos con una velocidad puesta, apaga y vuelve a nivelar. (Solo 02S) sin pérdida no se revisa, y no se puede revisar por el tapón: si perdió aceite, traba la flecha selectora, vacía por completo (tapón y perno pivote, con O-ring nuevo) y mete 1.9 L medidos por el orificio del interruptor F4 con manguera y embudo.
31. Lodera, cubrecárter, caja de filtro, base y batería bien sujeta; ruedas.
32. Batería: conecta primero el positivo. Contacto ON y OFF, ajusta el reloj, sube y baja completos todos los vidrios y sostén el botón hasta oír el clic. Los testigos de ESP y dirección se apagan al manejar recto a 15–20 km/h.

Fuentes: WM [desmontaje 0AJ](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/gearbox_mechanicsoperation_constructiondiff./removing_and_installing_gearbox/removing_and_installing_gearbox_golf_2009_%3F_with_1.4l_engine_and_passat_2011_%3F/removing_gearbox/) · [montaje 0AJ](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/gearbox_mechanicsoperation_constructiondiff./removing_and_installing_gearbox/removing_and_installing_gearbox_golf_2009_%3F_with_1.4l_engine_and_passat_2011_%3F/installing_gearbox/) · [desmontaje 02S](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_02s/gearbox_mechanicsoperation_constructiondiff./removing_and_installing_gearbox/removing_and_installing_gearbox_golf_2009_%3F_with_1.4_l_engine/removing_gearbox/) · [montaje 02S](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_02s/gearbox_mechanicsoperation_constructiondiff./removing_and_installing_gearbox/removing_and_installing_gearbox_golf_2009_%3F_with_1.4_l_engine/installing_gearbox/) · [clutch 0AJ](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/clutch_control/clutch/removing_and_installing_clutch/) · [clutch 02S](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_02s/clutch_control/clutch/clutch_in_connection_with_simple_flywheel/assembly_overview_clutch_in_connection_with_simple_flywheel/) · [ajuste de cables](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/gearbox_mechanicsoperation_constructiondiff./selector_mechanism/adjusting_selector_mechanism/) · [aceite 0AJ](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/gearbox_mechanicsoperation_constructiondiff./gearbox_oil/filling_with_gear_oil/) · [aceite 02S](https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_02s/gearbox_mechanicsoperation_constructiondiff./gearbox_oil/checking_and_topping_up_gear_oil/) · [batería](https://workshop-manuals.com/volkswagen/golf-mk6/vehicle_electrics/electrical_system/starter-current_supply-cc/disconnecting_and_reconnecting_battery/vehicles_with_battery_in_engine_compartment/connecting_battery_vehicles_with_battery_in_engine_compartment/) · [Sachs XTend](https://www.lott.de/media/documents/tecdoc_montageinformationen/86929167_montageinformation_34639617562967136589903.pdf)

## 7. Pasos — cambiar los tres soportes

**De dónde sale cada cosa.** VW no publica un capítulo "cambiar soporte" para el 1.4 TSI. De los capítulos del 1.4 TSI (motor y cajas 0AJ/02S) vienen: los torques, el montaje de la barra, la secuencia del soporte de caja, las cotas de alineación y la regla de cuándo quitar la barra. Del capítulo 1.8/2.0 TSI de la misma plataforma se toman: cambiar tornillos "uno tras otro", sostener sin levantar, aflojar unas 2 vueltas para ajustar y la cota "x". Del 2.0 TDI: la regla de no quitar tornillos de soporte sin la barra. El acceso al soporte derecho solo está descrito en un video de GTI.

1. Sube el carro a torres. Para el soporte de caja quita caja de filtro, batería y base; para solo el derecho, el capítulo 1.8/2.0 TSI dice que basta un gancho de ese lado.
2. Monta la barra soporte y toma el peso sin levantar el motor. No cargues el peso en el cárter: VW no lo documenta.
3. Quita el péndulo (3 tornillos, por abajo).
4. Soporte derecho: libera el acceso (en el GTI: cuello del lavaparabrisas y depósito de anticongelante; sin confirmar en 1.4 TSI). Quita sus tornillos, monta el soporte nuevo y presenta todos los tornillos nuevos a mano.
5. Soporte de caja: quita los tornillos a la consola y a la carrocería, cambia el soporte y presenta los tornillos nuevos a mano. La consola no se toca.
6. Trabaja un soporte lateral a la vez; no sueltes el segundo hasta tener el primero presentado.
7. Alinea con el conjunto colgado: al menos 10 mm entre el bracket del motor y el larguero derecho; la cara lateral del bracket paralela al brazo del soporte; del lado caja, bordes del brazo del soporte y de la consola paralelos, con la cota "x" igual en ambos extremos. Si no se cumple, afloja unas 2 vueltas los tornillos de los brazos y recoloca.
8. Aprieta los soportes laterales a torque y ángulo (sección 5).
9. Monta el péndulo con tornillos nuevos: primero los dos de la caja, después el del subchasis.
10. La barra puede quitarse solo cuando los tornillos de los dos soportes laterales están a su torque final (regla VW). Las fuentes no fijan si antes o después del péndulo; lo prudente es quitarla al final.

Fuentes: [WM alineación 1.4 TSI](https://workshop-manuals.com/volkswagen/golf-mk6/power_unit/4-cylinder_injection_engine_%281.4_l_direct_injection_engine_turbocharger%29/engine_assycylinder_blockcrankcase/removing_and_installing_engine_%28golf_golf_plus_eos_scirocco%29/installing_engine/) · [WM ajuste 1.8/2.0 TSI](https://workshop-manuals.com/volkswagen/golf-mk6/power_unit/4-cylinder_injection_engine_%281.8_and_2.0_l_engine_chain_drive%29/engine_assycylinder_blockcrankcase/assembly_mountings/adjusting_assembly_mountings_%28golf_eos_scirocco%29/) · [WM sostener motor 2.0 TDI](https://workshop-manuals.com/volkswagen/golf-mk6/power_unit/4-cylinder_diesel_engine_%282.0_l_engine_common_rail_generation_ii%29/engine_assycylinder_blockcrankcase/assembly_mountings/supporting_engine_in_installation_position/supporting_engine_in_installation_position_golf_and_scirocco/) · [1A Auto, soporte derecho GTI](https://www.1aauto.com/how-to-replace-passenger-engine-mount-2010-volkswagen-gti/video/43632)

## 8. Tips y errores comunes

- **[VW]** No pises el pedal de clutch con el esclavo suelto.
- **[VW]** Si faltan los casquillos guía habrá cambios duros, fallas de clutch y ruidos de caja.
- **[VW]** Tornillos de estiramiento y autofrenantes siempre nuevos, en roscas limpias y sin aceite.
- **[VW]** Hay un tornillo motor–caja escondido encima de la brida derecha.
- **[Valeo]** Errores más vistos (boletín para otros kits VAG): grasa de más en las estrías, plato mal asentado o mal apretado, y horquilla y perno de bola gastados.
- **[Valeo y foro]** La caja nunca debe colgar del disco ni de la flecha de mando.
- **[LuK]** Cambia siempre collarín y horquilla, y repara cualquier fuga de aceite antes de cerrar.
- **[LuK]** Conector de la marcha: jala unos 3 mm la pestaña roja para liberar el seguro.
- **[LuK]** Tiempo de tarifario en elevador: 3.7–4 h (otros Golf). Guías generales dan 6–10 h a un primerizo: aparta un fin de semana y un ayudante.
- **[Sachs]** Plato XTend: si lo comprimes de más, el resorte adicional se sale de posición.
- **[Foro, cajas 02Q]** No sueltes los tornillos grandes del soporte de caja sin el motor colgado; revisa la tensión de la barra antes de meterte.
- **[Foro Mk5 GTI]** El M14 del péndulo sale muy duro; el juego de tornillos nuevos costó unas £70.
- **[Foro]** Usa puntas XZN: con Allen o Torx barres los tornillos.

Fuentes: [Valeo CL-041](https://www.techtips.ie/Valeo/vag-clutch-installation-errors.pdf) · [Valeo, consejos](http://www.comercialsia.com/wp-content/uploads/2018/02/INFO-VALEO-EMBRAGUES.pdf) · [LuK/PMM, Golf 1.6 FSI](https://pmmonline.co.uk/technical/how-to-fit-clutch-vw-golf/) · [LuK/PMM, Golf](https://pmmonline.co.uk/technical/how-to-replace-a-clutch-on-a-volkswagen-golf/) · [Sachs XTend](https://www.lott.de/media/documents/tecdoc_montageinformationen/86929167_montageinformation_34639617562967136589903.pdf) · [MyTurboDiesel](https://myturbodiesel.com/d2/1000q/a5/transmission-removal-vw-jetta.htm) · [foro mk5golfgti](https://www.mk5golfgti.co.uk/forum/index.php/topic,133709.5/wap2.html) · [VWVortex](https://www.vwvortex.com/threads/diy-vr6-12v-transmission-removal-clutch-and-flywheel-replacement-with-pics.2598360/)

## 9. Hojas de procedimiento públicas

Sí hay un procedimiento público claro: el manual VW reproducido en workshop-manuals.com (sitio de terceros, en inglés, con diagramas). Los capítulos de caja son **ediciones de 2011** (0AJ: 10.2011; 02S: 12.2011), anteriores a tu carro. No apareció ninguna guía de foro, Haynes o en español para este motor y caja; las de fabricantes son genéricas.

- Caja 0AJ, índice: https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/
- 0AJ, desmontar caja (1.4 l): https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/gearbox_mechanicsoperation_constructiondiff./removing_and_installing_gearbox/removing_and_installing_gearbox_golf_2009_%3F_with_1.4l_engine_and_passat_2011_%3F/removing_gearbox/
- 0AJ, montar caja: https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/gearbox_mechanicsoperation_constructiondiff./removing_and_installing_gearbox/removing_and_installing_gearbox_golf_2009_%3F_with_1.4l_engine_and_passat_2011_%3F/installing_gearbox/
- 0AJ, torques: https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/gearbox_mechanicsoperation_constructiondiff./removing_and_installing_gearbox/removing_and_installing_gearbox_golf_2009_%3F_with_1.4l_engine_and_passat_2011_%3F/specified_torques/
- 0AJ, clutch: https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_0aj/clutch_control/clutch/removing_and_installing_clutch/
- 02S, desmontar caja (1.4 l): https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_02s/gearbox_mechanicsoperation_constructiondiff./removing_and_installing_gearbox/removing_and_installing_gearbox_golf_2009_%3F_with_1.4_l_engine/removing_gearbox/
- 02S, montar caja: https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_02s/gearbox_mechanicsoperation_constructiondiff./removing_and_installing_gearbox/removing_and_installing_gearbox_golf_2009_%3F_with_1.4_l_engine/installing_gearbox/
- 02S, torques: https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_02s/gearbox_mechanicsoperation_constructiondiff./removing_and_installing_gearbox/removing_and_installing_gearbox_golf_2009_%3F_with_1.4_l_engine/specified_torques/
- 02S, clutch: https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_02s/clutch_control/clutch/clutch_in_connection_with_simple_flywheel/removing_and_installing_clutch_in_connection_with_simple_flywheel/
- 02S, soportes: https://workshop-manuals.com/volkswagen/golf-mk6/power_transmission/6-speed_manual_gearbox_02s/gearbox_mechanicsoperation_constructiondiff./assembly_overview_assembly_mountings/
- Soportes 1.4 TSI CAXA, torques y diagramas: https://workshop-manuals.com/volkswagen/golf-mk6/power_unit/4-cylinder_injection_engine_%281.4_l_direct_injection_engine_turbocharger%29/engine_assycylinder_blockcrankcase/removing_and_installing_engine_%28golf_golf_plus_eos_scirocco%29/assembly_mountings/
- Soportes 1.4 TSI CAVD/CTHD: https://workshop-manuals.com/volkswagen/golf-mk6/power_unit/4-cylinder_injection_engine_%281.4_l_direct_injection_engine_turbocharger_and_supercharger%29/engine_assycylinder_blockcrankcase/assembly_mountings/assembly_overview_assembly_mountings_%28touran_golf_plus_eos_scirocco_golf_golf_cabriolet%29/
- Alineación de soportes (1.4 TSI): https://workshop-manuals.com/volkswagen/golf-mk6/power_unit/4-cylinder_injection_engine_%281.4_l_direct_injection_engine_turbocharger%29/engine_assycylinder_blockcrankcase/removing_and_installing_engine_%28golf_golf_plus_eos_scirocco%29/installing_engine/
- Péndulo y subchasis: https://workshop-manuals.com/volkswagen/golf-mk6/running_gear_axles_steering/front_suspension_drive_shafts/subframe_anti-roll_bar_suspension_links/assembly_overview_subframe_anti-roll_bar_suspension_links/
- Ajuste de soportes (1.8/2.0 TSI): https://workshop-manuals.com/volkswagen/golf-mk6/power_unit/4-cylinder_injection_engine_%281.8_and_2.0_l_engine_chain_drive%29/engine_assycylinder_blockcrankcase/assembly_mountings/adjusting_assembly_mountings_%28golf_eos_scirocco%29/
- Índice completo del Golf Mk6: https://workshop-manuals.com/volkswagen/golf-mk6/fullindex/
- Fabricantes: Sachs XTend https://www.lott.de/media/documents/tecdoc_montageinformationen/86929167_montageinformation_34639617562967136589903.pdf · herramienta SAC https://www.lasertools.co.uk/items/pdf/products/7027_Instructions.pdf · Valeo https://www.techtips.ie/Valeo/vag-clutch-installation-errors.pdf · LuK (Golf 1.6 FSI, misma plataforma, con fotos) https://pmmonline.co.uk/technical/how-to-fit-clutch-vw-golf/

En ese sitio usa las rutas que empiezan con `/power_unit/`; las cortas (`/4_cylinder_injection_engine_1_4_l_direct/`) están incompletas.

## 10. Lo que no se pudo confirmar

- Qué caja y qué letras trae tu carro; no hay tabla de asignación para México ni para letras posteriores a 2011.
- Tipo de volante (monomasa o bimasa) en CAXA/CAVD/CTHD manual.
- Número de parte y especificación del aceite de caja (VW remite a ETKA). Pistas sin verificar: 75W o 75W-80 GL-4, G 052 512 A2, G 052 527 A2.
- Torque de la base de batería, del perno pivote de la 02S y del bracket del motor al motor en el 1.4 TSI (el "40 Nm + 180°" que circula es de otro motor, EA888).
- Torque de la marcha en 1.4 de 118 kW con 02S, y cuál vale entre 80 y 75 Nm.
- Medidas de las puntas XZN, de los dados del 1.4 TSI y de los tornillos de los soportes laterales; si tu plato usa M6 o M7.
- Sufijos de los tres soportes, si el de caja es hidráulico, y números de la tornillería.
- Kit correcto para tu combinación y su contenido exacto; no se pudo leer ninguna hoja de montaje de LuK, Sachs o Valeo específica de esos kits.
- Altura mínima de torres, y tiempos reales en un 1.4 TSI.
- Precios mexicanos verificados de kits, soportes y tornillos.
- Torques de escape, cubrecárter y lodera; acceso exacto al soporte derecho del 1.4 TSI.
